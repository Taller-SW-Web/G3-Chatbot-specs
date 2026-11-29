# Uso de IA y código generado

> Registro histórico de autoría; no representa ownership vigente.

> Explica las dos formas en que el proyecto usa inteligencia artificial: como parte del producto (el asistente conversacional) y como apoyo para especificar, programar y revisar. Todo lo que se afirma aquí tiene respaldo en los repositorios.

## 1. IA dentro del producto: el asistente Botleta

El Canal Chatbot es un asistente de compras en lenguaje natural. El backend interpreta cada mensaje con un LLM que elige herramientas del sistema (*tool calling*) y responde en streaming. La decisión está en [ADR-0005](arquitectura/adr/ADR-0005-llm-con-tool-calling-detras-de-llmprovider.md) y el comportamiento en [SPEC-05 `motor-conversacion`](../openspec/specs/motor-conversacion/spec.md).

### 1.1 Cómo funciona un turno

1. El cliente envía un mensaje: `POST /api/v1/chat/conversaciones/{id}/mensajes`.
2. El backend arma el contexto acotado (system prompt, resumen y últimos mensajes) y el catálogo de herramientas habilitadas, y llama al modelo a través del puerto `LLMProvider`.
3. Si el modelo pide una herramienta (buscar productos, ver el detalle, agregar al carrito, solicitar el registro), el backend valida los argumentos, la ejecuta y le devuelve el resultado. El bucle tiene un máximo de 5 iteraciones por turno.
4. La respuesta llega al navegador por SSE en la misma respuesta del `POST` ([ADR-0021](arquitectura/adr/ADR-0021-streaming-por-sse-en-la-respuesta-del-post.md)): eventos `token` con el texto y `bloque` con los datos estructurados (carrusel, carrito, formularios).

### 1.2 Proveedor y configuración

| Aspecto | Valor vigente | Fuente |
|---|---|---|
| Proveedor | OpenAI (`OpenAILLMProvider` en el código; `OpenAIProvider` en el ADR), detrás del puerto `LLMProvider`; `ClaudeProvider` previsto sin implementar | ADR-0005, enmienda del 2026-10-11 |
| Modelo | `gpt-6-luna` | ADR-0005 |
| API | Responses API, con `store=false` (el proveedor no guarda la conversación) | ADR-0005, enmienda del 2026-10-16 |
| Razonamiento | `LLM_REASONING_EFFORT=none` por defecto | ADR-0005, enmienda del 2026-10-16 |
| Temperatura | 0,6 por defecto (`LLM_TEMPERATURE`) | ADR-0005, enmienda del 2026-10-11 |
| Clave | Solo en el backend (`LLM_API_KEY`), nunca en el frontend | ADR-0005 |

Cambiar de proveedor o de modelo es configuración, no código: el motor de conversación solo conoce el puerto.

### 1.3 Controles para que la IA no invente ni actúe de más

| Riesgo | Control | Dónde |
|---|---|---|
| El modelo inventa precios, stock o descuentos | Los datos comerciales salen siempre de las herramientas y se muestran en bloques estructurados, no en el texto del LLM. `OutputValidator` compara los montos, porcentajes y descuentos del texto con los resultados; está implementado y cableado en el turno (`src/modules/mod_chat/domain/output_validator.py`; PR #45 mergeado) | ADR-0005; `src/modules/mod_chat/domain/output_validator.py` (backend) |
| El modelo ejecuta acciones no deseadas | Argumentos validados, identidad tomada siempre del token (nunca de los argumentos del modelo) y confirmación en pantalla para acciones con efecto económico o irreversible | ADR-0005; SPEC-05 |
| *Prompt injection* desde los datos | Los resultados de las herramientas se envuelven en `<datos_herramienta>` y el system prompt indica tratarlos como datos, no como instrucciones | `src/application/prompts/system_prompt.py` (backend) |
| Datos sensibles hacia el proveedor | `SensitiveDataFilter` redacta contraseñas, tarjetas y documentos de identidad antes de enviar el texto al LLM | `src/domain/services/sensitive_data_filter.py` (backend); [`privacidad.md`](conversacion/privacidad.md) |
| El LLM no responde | Modo degradado: respuesta de respaldo con acciones rápidas; los botones siguen funcionando sin LLM | SPEC-05; ADR-0021 |
| Flujo transfronterizo de datos | El proveedor procesa fuera del Perú; se informa al cliente según la Ley 29733 | [`privacidad.md`](conversacion/privacidad.md) §3 |

### 1.4 Prueba con el modelo real

El 2026-10-16 se probó por primera vez contra la API real de OpenAI ([ADR-0005](arquitectura/adr/ADR-0005-llm-con-tool-calling-detras-de-llmprovider.md), enmienda del 2026-10-16). De esa prueba salieron decisiones concretas:

- Pasar de Chat Completions a la Responses API, porque `gpt-6-luna` rechazaba herramientas al razonar.
- Restringir la descripción de `solicitar_registro`, que el modelo usaba fuera de lugar.
- Asignar `id` a los bloques que llegaban sin él.

Resultado medido: turnos de 3 a 5 s; en el navegador, primer token a 1,19 s.

Estado 2026-11-29: la suite de evals existe (`tests/evals/`) y la corrida real [46166152507](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46166152507) dio **9/9, 0 skipped** con `gpt-6-luna`. Sigue pendiente el conjunto ampliado `evals/intenciones.jsonl` (120 frases, 90 % de acierto, ADR-0005); los 9 casos no equivalen a esa cobertura.

## 2. IA en el desarrollo: cómo se especificó y programó

### 2.1 Primero la especificación (SDD con OpenSpec)

El equipo trabaja con desarrollo guiado por especificaciones (*Spec-Driven Development*). La fuente de verdad es este repositorio, gestionado con [OpenSpec](https://github.com/Fission-AI/OpenSpec) y el flujo SDD de gentle-ai ([README §6](../README.md#6-cómo-trabajar-con-openspec)):

1. **Specs base:** 24 capacidades en `openspec/specs/<capacidad>/`, cada una con `spec.md` (requisitos con escenarios Dado, Cuando y Entonces) y `design.md` (integraciones, frontend, backend y desglose en tareas).
2. **Cambios:** todo cambio de comportamiento se propone en `openspec/changes/<cambio>/` con propuesta, specs delta, diseño y tareas. Ningún requisito se edita a mano en la spec base.
3. **Validación:** `npx @fission-ai/openspec@2.2.0 validate --specs` revisa el formato antes de integrar. No se usa `--strict`: el Gherkin está en español y el validador estricto exige `WHEN`/`THEN` en inglés.
4. **Archivo:** al aprobarse, el cambio se fusiona en la spec base y queda en `openspec/changes/archive/` con su fecha. Ejemplo: `2026-10-16-ajustar-calificacion-compra-y-entrega`, que separó la calificación de la entrega y la valoración de la compra (SPEC-24).
5. **Trazabilidad:** cada requisito lleva su línea *Trazabilidad*. `docs/producto/trazabilidad.md` enlaza requisito, historia de usuario, regla de negocio y endpoint. Al corte hay **124 requisitos y 467 escenarios**; los casos por escenario están en el [documento de casos de prueba](casos-prueba-hito-3.md).

Con esto, la IA genera código a partir de requisitos escritos, versionados y revisados, no a partir de pedidos sueltos.

### 2.2 Herramientas de IA usadas por el equipo

| Integrante | Herramienta | Uso principal |
|---|---|---|
| Nikol | Claude Code | Documentación y specs (evidencia de entregas, propuestas de UX, correcciones de SPEC-24), casos de prueba por escenario, verificación de commits y gestión de conversaciones (SPEC-05, Req. 1) |
| Mathias | Claude Code | Revisión de PR del equipo en backend y frontend. Backend: motor de conversación de SPEC-05 (conversaciones, bucle del agente, `LLMProvider` con OpenAI según ADR-0005, streaming por SSE según ADR-0021 y búsqueda), persistencia de conversaciones y adjuntos (SPEC-05 y SPEC-23) y despliegue en Railway (ADR-0020). Frontend: chat por SSE conectado al backend (ADR-0021) y migración a pnpm con CI. Specs: ADR, modelo C4 y planes de trabajo |
| Sebastian | opencode (LLM DeepSeek V4.1 Flash) | Contratos de módulos y cliente httpx base, cliente y mock de Seguridad (ADR-0017) y registro y verificación de correo (SPEC-01 y SPEC-02); specs SDD en OpenSpec, revisión de PRs y cierre con pruebas (pytest/Vitest) y CI |
| Sonny | OpenCode Go (LLM Muse Spark 1.3 XHigh) | Mocks de Productos e Inventario con respx (ADR-0017); catálogo de SPEC-06 y SPEC-09 en backend (`ManageCatalogUseCase`: búsqueda, detalle y similares, con fan-out agrupado, caché inyectable y errores de módulo) |
| David | opencode (LLM DeepSeek V4.1 Flash) | Carrito y validación de stock en backend y frontend (SPEC-10 y 11): `ManageCartUseCase` con carrito anónimo por conversación, validación de stock y errores problem+json, y `CartPage`, `BloqueCarrito` y `useCarrito` conectados al backend real; persistencia de checkout y postventa en backend y `MessageBubble`/`ProductCard`; cierre con pruebas (pytest/Vitest) y CI |
| Alonso | Deska (Codex) | Apoyo en la implementación y revisión de la integración de herramientas, acciones rápidas y modo degradado (SPEC-05) en backend y frontend, y ejecución de pruebas. |
| Diego | Gemini con Opencode | Implementación y revisión de frontend y backend: design system (tokens y componentes base), páginas de carrito, checkout e historial, `ChatPage`/`Sidebar` y autenticación (login, MFA y sesión, SPEC-03) |

Además del asistente de código, el flujo usa:

- **gentle-ai:** orquesta el flujo SDD (exploración, propuesta, specs delta, diseño, tareas, aplicación, verificación y archivo).
- **Engram:** memoria persistente donde se replican los planes de `odd/tasks/` entre sesiones.

### 2.3 Cómo se genera el código: orquestador y roles delegados

Las tareas grandes se ejecutan con un agente orquestador que reparte el trabajo en roles delegados. Los planes de trabajo de `odd/tasks/` registran cuál se usó en cada tramo:

- **Mapeador:** lee el código existente y resume dónde tocar, sin escribir.
- **Redactor:** escribe el código o la documentación de un tramo acotado.
- **Revisor:** revisa un PR en modo de solo lectura y reporta bloqueantes.
- **Orquestador:** lee el código central, vuelve a ejecutar las pruebas y aplica o pide correcciones antes de dar por cerrado el tramo.

Las decisiones de diseño no las toma la IA: quedan registradas con su responsable humano. Por ejemplo, Mathias decidió el transporte SSE (ADR-0021), el proveedor OpenAI y la temperatura (enmiendas del ADR-0005), y la PO decidió las correcciones de SPEC-24.

### 2.4 Cómo se controla el código generado

Ningún código generado entra sin pasar por los mismos controles que el código escrito a mano:

| Control | Cómo se aplica | Evidencia |
|---|---|---|
| Specs como contrato | El código implementa requisitos y escenarios ya escritos; las pruebas citan el escenario que cubren | [Casos de prueba](casos-prueba-hito-3.md) |
| Pruebas | Backend: **2013 unitarias y 87 de integración** (run `46191208312`). Frontend: **978 unitarias y 26 E2E** (run `46139308487`). | `tests/` de cada repo |
| CI obligatorio | `pytest` en el backend; `lint`, `typecheck`, `test` y `build` en el frontend | `.github/workflows/` de cada repo |
| Revisión humana | `development` (producción) y `main` (placeholder) protegidas: PR obligatorio con una aprobación, y se descartan aprobaciones si llegan commits nuevos | Protección de ramas en GitHub (backend y frontend) |
| Prueba manual | Los tramos con riesgo se verifican por HTTP o en el navegador contra una base migrada y, desde el 2026-10-16, contra el modelo real | ADR-0005 (enmienda del 2026-10-16) |
| Reglas de estilo | Archivos de código e identificadores de base de datos en inglés | [README §6](../README.md#6-cómo-trabajar-con-openspec) |

### 2.5 Ejemplos de correcciones sobre código generado

La revisión humana encontró y corrigió fallas reales en código asistido por IA:

- **Filtro de datos sensibles (PR #35, SPEC-05):** la primera versión dejaba pasar contraseñas y tarjetas hacia el LLM. La revisión pidió cambios y el PR se aprobó tras la corrección (`d50a3c8`).
- **Clientes de Productos (PR #39, ADR-0017):** las respuestas 4xx llegaban como datos válidos y una prueba no ejercitaba el cliente. Se corrigió antes del merge (`8cc6e61`).
- **Herramienta fuera de lugar (SPEC-01, `d215350`):** el modelo mostraba el formulario de registro ante preguntas de producto. Se corrigió la descripción de la herramienta y se verificó contra OpenAI.

## 3. Límites y riesgos aceptados

- La salida del LLM no es determinista; la suite de 9 evals existe y está en verde, pero el conjunto ampliado de intenciones (`evals/intenciones.jsonl`, 120 frases/90 %) aún no existe (sección 1.4).
- Costo y latencia por turno (riesgo R9 de `docs/producto/alcance.md`): se acotan con contexto limitado y un timeout de 15 s por llamada al modelo (`LLM_TIMEOUT_SECONDS`). El límite de mensajes por minuto está implementado en auth/carrito y en Kong (rate limiting perimetral).
- El código asistido por IA puede verse correcto y fallar en casos borde; por eso cada tramo se cierra con pruebas, CI y una aprobación humana, y los hallazgos se registran en los planes de trabajo (`odd/tasks/`).
