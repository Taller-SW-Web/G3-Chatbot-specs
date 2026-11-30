# Canal Chatbot — Especificaciones (SDD)

**Módulo:** Canal Chatbot (Cliente) · Marketplace Multicanal de productos deportivos · UNMSM 2026-II
**Actor principal:** Cliente final
**Canal:** solo web, **de uso mobile-first**. Es una aplicación propia de pantalla completa (patrón tipo ChatGPT/WhatsApp Web), no un widget embebido en otro módulo. Tiene su propio frontend y backend, igual que el resto de los módulos del curso.

Este repositorio es la **fuente de verdad de las especificaciones** del Canal Chatbot, gestionadas con [OpenSpec](https://github.com/Fission-AI/OpenSpec) y el flujo SDD de gentle-ai. No contiene código de aplicación: el backend y el frontend viven en repositorios hermanos (`G3-Chatbot-backend` y `G3-Chatbot-frontend`).

> **Estado de cierre (2026-11-29):** la auditoría de Hitos 1–6 está en [`docs/auditoria-hitos-2026-11-29.md`](docs/auditoria-hitos-2026-11-29.md); la preparación del Hito 6, en [`odd/tasks/hito-6.md`](odd/tasks/hito-6.md) y [`docs/evidencia-hito-6.md`](docs/evidencia-hito-6.md). La evidencia de Hitos 1, 3 y 4 está en `docs/evidencia-hito-1.md`, `docs/evidencia-hito-3.md` y `docs/evidencia-hito-4.md`. El catálogo de producción está degradado por G6; ver [`docs/operacion/estado-produccion.md`](docs/operacion/estado-produccion.md).

> **Cómo se trabaja:** la spec se lee antes de tocar código; si el código avanza sin estar en la spec, el cambio de spec viaja en el mismo cambio coordinado (PR de código + PR de specs enlazados) o se reporta con una issue en `G3-Chatbot-specs` asignada a `@Ankarmin` y `@MathiasTL`. Solo `@MathiasTL` y `@Ankarmin` abren PRs en specs; el resto no crea ramas ni PRs. Un PR de código toca un solo módulo y `shared/` exige la etiqueta `cross-modulo`. El flujo completo, la Definition of Done y la checklist de PR están en [`AGENTS.md`](AGENTS.md) y [`docs/flujo-de-trabajo.md`](docs/flujo-de-trabajo.md).

> **Ramas (2026-11-26):** `development` es la rama por defecto y la que despliega producción en los tres repos. `main` es un placeholder intencional de un único commit con solo `README.md`; no se promueve `development` a `main`. Ver la enmienda de [ADR-0020](docs/arquitectura/adr/ADR-0020-despliegue-en-railway-vercel-y-supabase.md).

> **Estado de hitos (2026-11-29):** Hitos 1–5 implementados con evidencia parcial; Hito 6 no listo para presentar. Ver la [auditoría](docs/auditoria-hitos-2026-11-29.md), la [evidencia del Hito 6](docs/evidencia-hito-6.md), el [plan del Hito 6](odd/tasks/hito-6.md), el [estado de producción](docs/operacion/estado-produccion.md) y el [informe de seguridad](docs/seguridad/informe-pruebas-seguridad.md).

Hay una especificación por capacidad, en `openspec/specs/<capacidad>/`. Cada capacidad tiene dos archivos:

- **`spec.md` (comportamiento):** Propósito, Contexto, Alcance y Fuera de alcance, Requisitos con escenarios, requisitos no funcionales y Criterio de completitud.
- **`design.md` (implementación):** las cuatro secciones para derivar issues:
  - **Integraciones:** los endpoints de otros módulos que consume, indicando si el contrato está confirmado o es provisional.
  - **Frontend:** los componentes React y su comportamiento.
  - **Backend:** los endpoints propios, los servicios y la persistencia.
  - **Desglose para issues:** tareas etiquetadas `[FE]`, `[BE]`, `[INT]` y `[QA]`.

Documentos transversales:

| Documento | Contenido |
|---|---|
| [`docs/contratos-integracion.md`](docs/contratos-integracion.md) | API propia del chatbot, endpoints consumidos de cada módulo, mapeo de estados y acuerdos pendientes |
| [`docs/modelo-datos.md`](docs/modelo-datos.md) | Tablas de la base de datos propia del chatbot |
| [`docs/producto/`](docs/producto/README.md) | Capa de producto sobre las specs: alcance, épicas, historias de usuario, reglas de negocio, Definición de Listo y de Terminado, y trazabilidad (no reemplaza a las specs) |
| [`docs/conversacion/`](docs/conversacion/README.md) | Diseño conversacional sobre las specs: persona y tono, catálogo de intenciones, diálogos de ejemplo, flujos, KPIs del chatbot y privacidad (no reemplaza a las specs) |
| [`docs/arquitectura/`](docs/arquitectura/README.md) | Modelo C4 (contexto, contenedores y componentes del backend) y registro de decisiones de arquitectura (ADR) sobre las specs (no reemplaza a las specs) |
| [`docs/design-system.md`](docs/design-system.md) | Sistema de diseño de los mockups: marca, tokens de color, tipografía, espaciado, componentes base, patrones por pantalla y accesibilidad |
| [`docs/propuestas-ux.md`](docs/propuestas-ux.md) | Las 3 propuestas de UX de retroalimentación del cliente (SPEC-24): reacción a una respuesta, calificación de la entrega y valoración de la compra |
| [`docs/uso-ia.md`](docs/uso-ia.md) | Uso de IA en el producto (LLM con tool calling y sus controles) y en el desarrollo (SDD con OpenSpec, roles delegados y cómo se revisa el código generado) |

> Esta versión incorpora la arquitectura hexagonal (frontend y backend) y los wireframes mobile ya definidos por el equipo. Las secciones marcadas 🧩 reflejan decisiones tomadas a partir de esos artefactos; lo que no estaba explícito en ellos queda anotado como supuesto.

---

## 1. Arquitectura

El sistema se organiza en un **monolito modular por capacidad** ([ADR-0025](docs/arquitectura/adr/ADR-0025-monolito-modular-por-capacidad.md), que homologa el ADR-0024 del backend): 8 módulos con el mismo id en backend y frontend (`mod-auth`, `mod-catalog`, `mod-cart`, `mod-shipping`, `mod-checkout`, `mod-orders`, `mod-postventa`, `mod-chat`) y `shared/` como kernel. **Dentro de cada módulo** se conserva la **arquitectura hexagonal (puertos y adaptadores)** de ADR-0002, con su propio núcleo de dominio y casos de uso independientes del framework.

El mapa operativo (DAG, superficie pública, contrato, auto-discovery y gates) está en [`docs/arquitectura/modularizacion.md`](docs/arquitectura/modularizacion.md). El diagrama y la tabla de 8 casos de uso que siguen son la vista histórica de la fase 0: se mantienen como referencia, pero el corte vigente es por módulo.

> Las vistas C4 (contexto, contenedores y componentes) y las decisiones de arquitectura (ADR) están en [`docs/arquitectura/`](docs/arquitectura/README.md).

### 1.1 Frontend — Next.js (App Router) hexagonal

```mermaid
graph LR
    subgraph FE ["Frontend Next.js — src/"]
        Usuario["Usuario<br>Browser / móvil"]
        subgraph Nucleo ["Núcleo hexagonal"]
            AppShell["AppShell (layout) + App Router<br>inbound / orquesta"]
            UI["Componentes UI<br>ChatWindow, MessageBubble,<br>ProductCard, CartWidget,<br>ContactFormWidget"]
            CU["Casos de uso (application)<br>enviarMensaje, cargarHistorial,<br>listarConversaciones, buscarConversaciones,<br>agregarProductoAlCarrito, validarContactoUseCase…"]
            Dom["Dominio + Ports<br>Mensaje, ProductoUI, Cliente"]
            Store["chatStore<br>Estado observable<br>Token en LocalStorage"]
        end
        Axios["Axios Adapter<br>REST / outbound<br>interceptor JWT"]
        WS["SSE Adapter<br>lector de streaming de respuesta"]
        DI["DI + apiConfig<br>infrastructure<br>container.ts · apiConfig.ts"]
    end
    Backend["Backend Chatbot<br>API externa"]

    Usuario -->|interactúa| AppShell
    AppShell -->|renderiza| UI
    AppShell -->|invoca via useChat| CU
    CU -->|suscribe / actualiza-lee| Store
    CU -->|opera sobre| Dom
    CU -->|via ChatbotApiPort| Axios
    CU -->|via StreamingPort| WS
    DI -.->|DI + apiConfig| Axios
    DI -.->|URL base| Backend
    Axios -->|REST / Axios| Backend
    WS -->|SSE en la respuesta del POST| Backend
```

### 1.2 Backend — FastAPI hexagonal

> **Vigente:** el backend es un monolito modular por capacidad (8 módulos, `shared/` como kernel) y el hexagonal se aplica **dentro de cada módulo**. El diagrama siguiente es la vista de capas de la fase 0; el mapa real está en [`docs/arquitectura/modularizacion.md`](docs/arquitectura/modularizacion.md).

```mermaid
graph LR
    Clientes["Clientes<br>Frontend Web (React)"]
    subgraph BE ["Chatbot Backend · FastAPI + DI Container"]
        subgraph Entrada ["Borde de entrada · HTTP / SSE"]
            REST["API REST + streaming SSE<br>chatbot_router.py"]
        end
        CU["Casos de uso (application)<br>8 casos de uso"]
        Dom["Dominio<br>entities · services · VO<br>Conversación, Pedido, Cliente"]
        Estado[("Estado conversación<br>conversacion_postgres_adapter")]
    end
    PRO["Productos y Ofertas<br>catálogo y ofertas"]
    VEN["Ventas y Postventa<br>pedidos y postventa"]
    DES["Despacho y Entrega<br>tracking de entregas"]
    SEG["Seguridad y Usuarios<br>auth y usuarios"]

    Clientes -->|HTTPS| REST
    REST --> CU
    CU -->|reglas de dominio| Dom
    CU -->|guarda estado| Estado
    CU -->|API asíncrona| PRO
    CU -->|API asíncrona| VEN
    CU -->|API asíncrona| DES
    CU -->|API asíncrona| SEG
```

Los **8 casos de uso** del núcleo backend agrupan las 24 specs de este repositorio:

| Caso de uso | Agrupa |
|---|---|
| `GestionarConversacionUseCase` | SPEC-05 (crear, listar, buscar, cargar historial), SPEC-23 (cargar, enviar y quitar adjuntos, URLs firmadas) |
| `InterpretarYResponderUseCase` | SPEC-05 (tool calling, streaming por SSE), SPEC-23 (imágenes como entrada del LLM) |
| `GestionarCatalogoUseCase` | SPEC-06, 07, 08, 09 |
| `GestionarCarritoUseCase` | SPEC-10, 11, 13 |
| `GestionarCheckoutUseCase` | SPEC-12, 14 |
| `GestionarPedidoUseCase` | SPEC-15, 16, 17 |
| `GestionarSeguimientoUseCase` | SPEC-18 |
| `GestionarPostventaUseCase` | SPEC-19, 20, 21, 22 |

> 🧩 Esta agrupación en 8 casos de uso es la **vista histórica de la fase 0**. El corte vigente es por capacidad: 8 módulos con el mismo id en backend y frontend ([ADR-0025](docs/arquitectura/adr/ADR-0025-monolito-modular-por-capacidad.md)). El caso de uso sigue existiendo dentro de cada módulo; el mapa real está en [`docs/arquitectura/modularizacion.md`](docs/arquitectura/modularizacion.md).
>
> 🧩 SPEC-24 (retroalimentación del cliente) no cae en ninguna fila: su [`design.md`](openspec/specs/retroalimentacion-cliente/design.md) propone un caso de uso propio, `GestionarRetroalimentacionUseCase`, separado de `GestionarConversacionUseCase`. Sumarlo como noveno caso de uso requiere actualizar [ADR-0018](docs/arquitectura/adr/ADR-0018-agrupacion-del-nucleo-en-ocho-casos-de-uso.md), igual que la pregunta pendiente sobre los servicios de identidad.

### 1.3 Principios

1. **El backend sigue siendo un BFF.** El frontend solo habla con el backend del chatbot; es este quien llama a los demás módulos. Los tokens de servicio hacia Productos, Ventas, Despacho y Seguridad se gestionan en el backend, nunca en el navegador.
2. **REST, con streaming SSE en la respuesta del envío.** El REST atiende las acciones que crean o modifican estado (agregar al carrito, pagar, etc.) y las lecturas puntuales; la respuesta del asistente (efecto "escribiendo en vivo", token por token) se transmite por **Server-Sent Events en la respuesta del `POST` que envía el mensaje** ([ADR-0021](docs/arquitectura/adr/ADR-0021-streaming-por-sse-en-la-respuesta-del-post.md), que reemplaza al ADR-0007). No hay WebSocket ni conexión persistente para el chat.
3. **Doble vía de entrada, una sola lógica.** Cada acción se puede disparar por texto libre (el LLM decide la herramienta) o por un botón de la UI (la acción va directo al caso de uso, sin LLM). Las dos vías ejecutan el mismo caso de uso.
4. **El LLM no inventa datos.** Precios, stock, estados de pedido y descuentos provienen siempre de las herramientas. Las tarjetas y los resúmenes se renderizan con esos datos estructurados, no con el texto del LLM.
5. **Los datos sensibles nunca pasan por el LLM.** Contraseñas, códigos OTP y datos de tarjeta se capturan en formularios seguros de la UI y se envían a endpoints dedicados. 🧩 Esta garantía cubre el texto: las imágenes que el cliente adjunta al chat (SPEC-23) sí llegan al LLM y no se redactan automáticamente; se mitiga con un aviso previo y se documenta como riesgo residual en `docs/conversacion/privacidad.md`.
6. **Sin acceso a bases de datos ajenas.** Todo se hace por API, según la matriz del curso. El chatbot es dueño de: conversaciones, carrito, checkout, intentos de pago simulados y referencias locales a pedidos, reclamos y solicitudes de devolución.
7. **Nunca se asume disponibilidad.** Si un módulo no responde, la operación se rechaza de forma controlada y se informa al cliente.
8. **Next.js solo como frontend.** Next.js aporta el enrutamiento (App Router) y el renderizado de la interfaz; no actúa como BFF. No se usan Route Handlers, Server Actions ni componentes de servidor para llamar al backend del chatbot ni a otros módulos. Las pantallas que dependen de la sesión, el chat o el carrito son componentes de cliente (`'use client'`), porque el token vive en LocalStorage y no existe en el servidor. La configuración de servidor de Next se limita a cabeceras de seguridad como la `Content-Security-Policy`.

### 1.4 Token y sesión — decisión del equipo

El frontend guarda el `accessToken` en **`chatStore` respaldado por LocalStorage** (según la arquitectura del equipo), con el interceptor de Axios adjuntándolo en cada llamada REST y en el `POST` que abre el stream SSE. Esto reemplaza el patrón de cookie `httpOnly` + refresh por el BFF que se había propuesto antes.

> 🧩 **Riesgo aceptado:** guardar el token en LocalStorage lo expone a robo vía XSS (a diferencia de una cookie `httpOnly`). Mitigaciones mínimas que las specs de identidad (SPEC-01 a SPEC-04) deben implementar:
> - Sanitizar todo contenido que se renderiza desde el LLM o desde otros módulos (nunca `dangerouslySetInnerHTML` con texto no controlado).
> - Cabecera `Content-Security-Policy` estricta en el frontend.
> - `accessToken` de vida corta (los 15 min que ya define Seguridad) y `refreshToken` **fuera de LocalStorage**, en cookie `httpOnly` gestionada por el backend, para que un XSS robe como máximo 15 minutos de sesión.
> - Cierre de sesión en el backend (`POST /auth/logout`) invalida también el refresh.

### 1.5 Stack

| Capa | Tecnología |
|---|---|
| Frontend | Next.js (App Router, usado solo como frontend) + React + TypeScript, arquitectura hexagonal propia (`inbound/`, `application/`, `domain/`, `outbound/`, `infrastructure/`), TanStack Query, Zustand (`chatStore`), React Hook Form + Zod, Tailwind CSS |
| Backend | Python 3.12, **FastAPI** (`chatbot_router.py` REST con streaming SSE en la respuesta del `POST` de mensajes), arquitectura hexagonal (`domain/`, `application/`, `adapters/inbound/`, `adapters/outbound/`), Pydantic v2, SQLAlchemy 2 + Alembic, httpx async, PyJWT (JWKS), APScheduler para el worker de outbox |
| LLM | Adaptador `LLMProvider` (puerto outbound) con implementaciones Claude y OpenAI (tool calling); el streaming de la respuesta se emite al frontend por SSE desde `chatbot_router.py` |
| Base de datos | PostgreSQL (`conversacion_postgres_adapter`), alojado en Supabase (plan gratuito; PostgreSQL 18 sin confirmar) |
| Imágenes del chat (SPEC-23) | Puerto `AttachmentStorage` con `SupabaseAttachmentStorage` (adaptador implementado; bucket/variables pendientes) y `LocalAttachmentStorage`; producción usa `ATTACHMENT_STORAGE=local` como excepción documentada, no como cierre. El LLM (`gpt-6-luna`, visión sin verificar) recibe las imágenes en base64 |
| Correo | SMTP (Mailtrap en desarrollo) |
| Pruebas | pytest, respx (mocks HTTP), Prism para el mock de Seguridad, Vitest + Testing Library, Playwright (E2E) |
| Diseño | [Figma](https://www.figma.com/design/RjFXUJR82LQ2vSd6UP2xEj/Chatbot?node-id=1116-2&p=f&t=o8r5m6UtTPqXuxOn-0) · [wireframes (inventario)](docs/wireframes/README.md) · [sistema de diseño](docs/design-system.md) · [propuestas de UX](docs/propuestas-ux.md) |

> ✅ **Aprobado por el profesor:** los lineamientos del curso listan Java Spring Boot, .NET Core o Node.js como backend; el equipo optó por Python/FastAPI y el profesor lo aceptó.

---

## 2. Pantallas de la aplicación 🧩

A partir de los wireframes mobile del equipo, la app tiene esta navegación (todas a pantalla completa, no como superposición):

| Pantalla | Contenido | Specs relacionadas |
|---|---|---|
| **Inicio** (`HomePage`, ruta `/`) | Banner de ofertas, grid de "Productos en oferta", campo de chat en la parte inferior y acciones rápidas fijas "Ver ofertas", "Rastrear pedido" y "Ayuda con devolución". | SPEC-06, 08, 09, 05 |
| **Barra lateral** (`Sidebar`, overlay) | "Nuevo chat", acceso a "Buscar chats", "Historial de pedidos", lista de conversaciones recientes y pie con `SesionIndicator` para abrir "Mi cuenta" o iniciar sesión | SPEC-03, 05, 17 |
| **Buscar chats** (`SearchChatsPage`, ruta `/buscar`) | Pantalla completa con búsqueda enfocada, recientes con título, vista previa y fecha, resultados resaltados y estado sin coincidencias | SPEC-05 |
| **Mi cuenta** (`AccountPage`, ruta `/cuenta`) | Pantalla completa de solo lectura con perfil, celular enmascarado y estado de verificación, último documento enmascarado, accesos a pedidos/reclamos, sección "Ayúdanos a mejorar" (sugerencias y bugs) y cierre de sesión | SPEC-03, 04, 17, 20, 24 |
| **Conversación** (`ChatPage`, ruta `/chat/[id]`) | Historial de mensajes, 👍/👎 y "Copiar" bajo cada respuesta, tarjetas inline con "Preguntar en el chat", entrada de texto, adjuntos, tres acciones rápidas fijas y popup "Califica tu compra" tras el pago | SPEC-05 a 09, 17, 18, 20, 22, 23, 24 |
| **Carrito** (`CartPage`, ruta `/carrito`, pantalla completa vía ícono con badge) | Líneas, cantidades, subtotal, botón de pago | SPEC-10, 11, 13 |
| **Checkout** (`CheckoutPage`, ruta `/checkout`) | Total a pagar, documento con nota informativa, dirección de envío (campos libres), método de pago (**solo tarjeta**) | SPEC-12, 14 |
| **Historial de pedidos** (`OrderHistoryPage`, ruta `/pedidos`, pestañas) | "En proceso", "Entregados", "Reembolsos"; las tarjetas permiten "Preguntar en el chat"; el detalle de un pedido entregado muestra al pie la calificación de la entrega (caritas) | SPEC-17, 18, 21, 22, 24 |
| **Detalle de pedido** (`OrderDetailPage`, ruta `/pedido?pedidoId=`) | Líneas, envío e historial del pedido; si está `ENTREGADO`, el CSAT (tres caritas + comentario opcional) va al pie. No se monta en la lista | SPEC-17, 18, 24 |

🧩 Totales verificados el 2026-11-29: **24 specs, 124 requisitos, 467 escenarios, 116 historias, 457 puntos y 182 reglas de negocio**. Se recalculan desde las specs, historias y catálogo de reglas, sobre las specs base vigentes (archivados `alinear-specs-con-prototipo` y `alinear-specs-con-ventas` el 2026-11-21, `alinear-postventa-g5` el 2026-11-22, `alinear-filtros-pedidos-g5` el 2026-11-22 y el delta M5 con `csatEnviado`; el total de escenarios pasó de 399 a 416 al contarlos directamente en las specs, a 420 con los escenarios de postventa, a 422 con los dos filtros de pedidos, a 424 con las validaciones de CSAT y rango invertido, y a 449 con el delta M5 y `csatEnviado`).

> 🧩 El wireframe de checkout mostraba también "Efectivo / Pago contra entrega"; se retira porque el curso pide explícitamente **simulación de pago con tarjeta** para este canal (ver SPEC-14, sección *Fuera de alcance*).
> 🧩 La pestaña "Reembolsos" del historial se cubre con las specs nuevas SPEC-21 y SPEC-22, coordinadas con F3 (Devoluciones y cambios) y F4 (Reembolsos y extornos) de Ventas y Postventa.
> 🧩 El checkout del wireframe captura la dirección en campos libres (nombre, dirección exacta, referencia) en vez de elegir entre direcciones guardadas de Seguridad. SPEC-12 se ajustó a ese flujo, con la opción de guardarla en Seguridad para la próxima compra.

---

## 3. Índice de especificaciones

| ID | Capacidad | Especificación | Grupo | Requiere sesión |
|---|---|---|---|---|
| [SPEC-01](openspec/specs/registro-cliente/spec.md) | `registro-cliente` | Registro de cliente | Identidad | No |
| [SPEC-02](openspec/specs/verificacion-correo/spec.md) | `verificacion-correo` | Verificación de correo | Identidad | No |
| [SPEC-03](openspec/specs/inicio-sesion/spec.md) | `inicio-sesion` | Inicio de sesión, MFA y gestión de sesión | Identidad | — |
| [SPEC-04](openspec/specs/validacion-celular/spec.md) | `validacion-celular` | Validación de celular por OTP | Identidad | Sí |
| [SPEC-05](openspec/specs/motor-conversacion/spec.md) | `motor-conversacion` | Motor de conversación, conversaciones múltiples e interpretación de intención | Transversal | No |
| [SPEC-06](openspec/specs/busqueda-filtrado/spec.md) | `busqueda-filtrado` | Búsqueda y filtrado de productos | Descubrimiento | No |
| [SPEC-07](openspec/specs/recomendacion/spec.md) | `recomendacion` | Recomendación por necesidad | Descubrimiento | No |
| [SPEC-08](openspec/specs/ofertas-promociones/spec.md) | `ofertas-promociones` | Consulta de ofertas y promociones | Descubrimiento | No |
| [SPEC-09](openspec/specs/tarjetas-detalle-producto/spec.md) | `tarjetas-detalle-producto` | Carrusel, tarjetas y detalle de producto | Descubrimiento | No |
| [SPEC-10](openspec/specs/validacion-stock/spec.md) | `validacion-stock` | Validación de stock | Carrito | No |
| [SPEC-11](openspec/specs/gestion-carrito/spec.md) | `gestion-carrito` | Gestión del carrito | Carrito | No |
| [SPEC-12](openspec/specs/direccion-cotizacion-envio/spec.md) | `direccion-cotizacion-envio` | Dirección de entrega y cotización de envío | Checkout | Sí |
| [SPEC-13](openspec/specs/cupones/spec.md) | `cupones` | Cupones de descuento | Checkout | Sí |
| [SPEC-14](openspec/specs/checkout-pago/spec.md) | `checkout-pago` | Checkout y simulación de pago con tarjeta | Checkout | Sí |
| [SPEC-15](openspec/specs/grabacion-pedido/spec.md) | `grabacion-pedido` | Grabación del pedido | Checkout | Sí |
| [SPEC-16](openspec/specs/notificacion-confirmacion/spec.md) | `notificacion-confirmacion` | Notificación de confirmación por correo | Checkout | Sí |
| [SPEC-17](openspec/specs/consulta-estado-pedido/spec.md) | `consulta-estado-pedido` | Consulta de estado del pedido | Seguimiento | Sí |
| [SPEC-18](openspec/specs/seguimiento-despacho/spec.md) | `seguimiento-despacho` | Seguimiento del despacho en ruta | Seguimiento | Sí |
| [SPEC-19](openspec/specs/creacion-reclamo/spec.md) | `creacion-reclamo` | Creación de reclamo | Postventa | Sí |
| [SPEC-20](openspec/specs/consulta-reclamo/spec.md) | `consulta-reclamo` | Consulta de estado y respuesta del reclamo | Postventa | Sí |
| [SPEC-21](openspec/specs/solicitud-devolucion-cambio/spec.md) | `solicitud-devolucion-cambio` | Solicitud de devolución o cambio | Postventa | Sí |
| [SPEC-22](openspec/specs/consulta-devolucion-reembolso/spec.md) | `consulta-devolucion-reembolso` | Consulta de estado de devolución y reembolso | Postventa | Sí |
| [SPEC-23](openspec/specs/adjuntos-imagenes-chat/spec.md) | `adjuntos-imagenes-chat` | Adjuntos de imágenes en el chat (visión del LLM) | Transversal | No |
| [SPEC-24](openspec/specs/retroalimentacion-cliente/spec.md) | `retroalimentacion-cliente` | Retroalimentación del cliente: reacciones, calificación de la entrega, valoración de la compra y sugerencias | Transversal | Parcial |

### Orden sugerido de implementación

1. **Hito 3 (demo 1):** SPEC-05 (base del chat, conversaciones múltiples y herramientas), 06, 09, 10, 11, 01, 02 y 03.
2. **Hito 4 (integración):** SPEC-04, 07, 08, 12, 13, 14, 15, 16 y SPEC-23 (imágenes en el chat, después del núcleo del Hito 3).
3. **Hito 5–6:** SPEC-17 a SPEC-22 y SPEC-24 (la calificación de la entrega depende del detalle del pedido de SPEC-17), más el endurecimiento de los RNF y las pruebas de performance.

---

## 4. Trazabilidad con los lineamientos del curso

| Lineamiento (Canal Chatbot) | Specs |
|---|---|
| Consulta conversacional de productos mediante lenguaje natural | SPEC-05, SPEC-06 |
| Búsqueda de productos por características: precio, categoría, marca | SPEC-06, SPEC-09 |
| Recomendación de productos según necesidades | SPEC-07 |
| Consulta de ofertas y promociones | SPEC-08, SPEC-13 |
| Agregar productos al carrito mediante conversación | SPEC-10, SPEC-11 |
| Validación del número celular y correo del cliente | SPEC-02, SPEC-04 |
| Grabación del pedido y pago con tarjeta | SPEC-12, SPEC-14, SPEC-15 |
| Notificaciones por correo del pedido al cliente | SPEC-16 |
| Consulta del estado de un pedido | SPEC-17, SPEC-18 |
| (Extensión) Registro e inicio de sesión | SPEC-01, SPEC-03 |
| (Extensión) Reclamos desde el canal | SPEC-19, SPEC-20 |
| (Extensión, a partir del wireframe de historial) Devoluciones, cambios y reembolsos | SPEC-21, SPEC-22 |
| (Extensión) Imágenes adjuntas al chat interpretadas por el LLM (el audio queda fuera de alcance) | SPEC-23 |
| (Extensión, a partir de los mockups del equipo) Retroalimentación del cliente: reacciones, calificación de la entrega, valoración de la compra y sugerencias | SPEC-24 |

---

## 5. Convenciones

- **Formato de API:** JSON en `camelCase`, enumeraciones en `UPPER_SNAKE_CASE`, fechas ISO 8601 en UTC y moneda `PEN` con 2 decimales. En la interfaz, las fechas se muestran en hora de Lima (UTC-5).
- **Errores de la API propia:** `application/problem+json` con campo `code`, alineado con Seguridad. El frontend ramifica por `code`, nunca por el texto.
- **Idempotencia:** toda operación que crea algo en otro módulo o mueve dinero (pedido, pago, reclamo, solicitud de devolución, reenvío de confirmación y sugerencia) lleva un `Idempotency-Key`; las reacciones, la valoración de compra y el CSAT usan clave natural (ver ADR-0012).
- **Contratos provisionales:** donde el otro módulo aún no publicó su contrato, la spec lo marca como **(provisional)**. La lista completa está en [`docs/contratos-integracion.md`](docs/contratos-integracion.md) §6.
- **Criterios de aceptación:** cada escenario DADO/CUANDO/ENTONCES debe tener al menos una prueba automatizada que lo referencie por nombre.
- **Idioma de los nombres:**
  - Código (backend y frontend): todos los directorios y archivos de código van en inglés.
  - Base de datos: tablas, columnas, valores de enumeración, constraints, índices y archivos de migración van en inglés (ver `odd/tasks/db-english-naming.md`).
  - Specs: los directorios y archivos de SPEC siguen en español (`openspec/specs/gestion-carrito`, `docs/conversacion/`), igual que la prosa de los documentos.

---

## 6. Cómo trabajar con OpenSpec

- **Specs principales:** `openspec/specs/<capacidad>/spec.md` es la línea base vigente de cada capacidad; `design.md` guarda el detalle de implementación. No se editan a mano para introducir cambios de comportamiento.
- **Cambios:** todo cambio nuevo se trabaja en `openspec/changes/<cambio>/` mediante el flujo SDD de gentle-ai (exploración, propuesta, specs delta, diseño, tareas, aplicación, verificación y archivo). Al archivar, las specs delta se fusionan en `openspec/specs/` y el cambio se mueve a `openspec/changes/archive/`.
- **Validación:** `npx @fission-ai/openspec validate --specs` comprueba el formato de todas las specs. No se usa `--strict`: el Gherkin está en español (`DADO`/`CUANDO`/`ENTONCES`) y el modo estricto espera `WHEN`/`THEN` en inglés; sin `--strict` las 24 specs pasan y los avisos quedan como advertencia.
- **Formato híbrido:** el contenido está en español neutro y profesional, pero las palabras clave estructurales de OpenSpec se mantienen en inglés para que el parser y las fusiones de archivo funcionen:
  - Encabezados `## Purpose`, `## Requirements`, `### Requirement: <nombre en español>` y `#### Scenario: <nombre en español>`.
  - La primera oración de cada requisito incluye la palabra clave RFC 2119 en español con su equivalente en inglés entre paréntesis: `DEBE (SHALL)`, `NO DEBE (SHALL NOT)`, `DEBERÍA (SHOULD)`, `PUEDE (MAY)`.
  - Los escenarios se escriben como viñetas con Gherkin en español y en negrita: `- **DADO** …`, `- **CUANDO** …`, `- **ENTONCES** …`, `- **Y** …`.
  - Cada requisito tiene al menos un escenario y una línea *Trazabilidad* con su SPEC y número de requisito de origen.
- **Configuración:** las reglas del proyecto para SDD están en `openspec/config.yaml`.

---

## 7. Flujo de trabajo

La spec es el contrato del equipo. El ciclo es:

```text
spec → implementación → tests → contrato → PR por módulo → revisión de coherencia → merge
```

Reglas que no se negocian:

1. **Se lee la spec del módulo antes de tocar código.** `spec.md` para el comportamiento y `design.md` para el contrato.
2. **Si el código avanza sin estar en la spec, el cambio de spec viaja en el mismo cambio coordinado.** Es un *spec delta* obligatorio, no un pendiente: PR de código + PR de specs enlazados, o issue en `G3-Chatbot-specs` asignada a `@Ankarmin` y `@MathiasTL`. Solo los owners habilitados abren PRs en specs.
3. **Revisión de coherencia.** Lo nuevo no contradice specs previas, estados ya cerrados ni ADR; si hay conflicto, se marca la decisión y se actualiza la spec o el ADR.
4. **Un PR/MR por módulo.** `shared/` solo entra con la etiqueta `cross-modulo` y revisión del owner de plataforma.
5. **Contrato antes que UI.** Endpoint nuevo → `design.md` + OpenAPI → adapter del frontend + `module.manifest.ts` en el mismo cambio.

La Definition of Done, la checklist de PR y el detalle por paso están en [`AGENTS.md`](AGENTS.md) y [`docs/flujo-de-trabajo.md`](docs/flujo-de-trabajo.md). El mapa de módulos y el DAG, en [`docs/arquitectura/modularizacion.md`](docs/arquitectura/modularizacion.md). La auditoría vigente de specs contra código, en [`docs/auditoria-specs-2026-11.md`](docs/auditoria-specs-2026-11.md).
