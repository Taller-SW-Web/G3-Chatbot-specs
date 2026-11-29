# Auditoría de Hitos 1–6 — Canal Chatbot G3

> **Fecha de corte:** 2026-11-29 (UTC).
> **Rama auditada:** `development` en los tres repositorios.
> **Commits de referencia:** specs `7f45b33`, backend `ef195cb`, frontend `0c24277`.
> **Modo:** solo lectura. No se modificó código, no se abrieron PRs y no se ejecutaron escrituras en producción.
> **Objetivo:** determinar qué falta para cerrar los Hitos 1–5 y preparar el Hito 6, separando huecos de **specs/docs** de huecos de **implementación**.

## 1. Veredicto ejecutivo

| Hito | Artefactos | Evidencia presentable | Veredicto |
|---|---|---|---|
| Hito 1 — arquitectura, SDD, wireframes | Sí | No existía `docs/evidencia-hito-1.md`; wireframes sin export | **Parcial** |
| Hito 2 — repositorio, BD, design system, UX | Sí | `docs/evidencia-hito-2.md` existe, pero es histórica y habla de `main` | **Cumple con nota de vigencia** |
| Hito 3 — Demo 1 | Sí | Sin documento de cierre ni guion; G6 caído; E2E real rojo | **Parcial** |
| Hito 4 — CI/CD, APIs, demo, seguridad | Sí | Sin documento de cierre ni guion; P1 de seguridad abiertos | **Parcial** |
| Hito 5 — calidad, seguridad, performance, async, gateway | Sí | `docs/evidencia-hito-5.md` desactualizado; catálogo roto; bypass del gateway | **Parcial** |
| Hito 6 — presentación final | No | Sin plan, arquitectura final, OWASP, demo, observabilidad ni evidencia consolidada | **No preparado** |

**Conclusión:** los Hitos 1–5 están implementados en su mayor parte, pero **no están al 100% documentalmente**. El Hito 6 no tiene plan ni artefactos de cierre. El bloqueo más urgente es la caída de G6 Productos, que rompe el catálogo y la demo.

## 2. Estado técnico verificado

- Backend `origin/development` `ef195cb`; frontend `0c24277`; specs `7f45b33`.
- Backend CI `46191208312`: 20 jobs en verde (contrato, integración, DAST, Trivy, Sonar, gateway, `test`).
- Frontend CI `46139308487`: Lighthouse, E2E, build, audit y Sonar en verde.
- Evals reales `46166152507`: **9/9**, 0 skipped, `gpt-6-luna`.
- Performance `46146016505`: checkout paralelo, **29,55 compras/s**, 7 098 eventos consumidos, 0 fallos.
- `docs/evidencia-hito-5.md` sigue diciendo 7/9, H5-P3 pendiente y H5-F1 abierta; **está desactualizado**.
- Producción: `/health` 200 (`emailMode: fake`), `/health/ready` 200, frontend 200 y Kong 3.9.5; **catálogo 503/404** por G6; `GET /api/v1/sesion/perfil` directo responde 401, no 403 de gateway (#283).
- E2E real `46170508677`: 2 fallos, 1 pase; la búsqueda de productos no devuelve tarjetas.
- `Catalog warm-up` `46221270792`: falló a las 03:38 UTC; el workflow usa el parámetro correcto `tamanio=1`. La causa es G6, no un typo.

## 3. Matriz por criterio

### Hito 1 (25%)

| Criterio | Estado | Evidencia | Brecha |
|---|---|---|---|
| Arquitectura preliminar | Cumple | `README.md` (vista fase 0), `docs/arquitectura/c4.md`, ADR-0001…0018, commit `d7a65c1`; ADR-0025 es el corte vigente | Falta empaquetar la evidencia y decidir el estado de ADR-0018 |
| Funcionalidades por integrante | Parcial | `docs/producto/epicas.md`, `trazabilidad.md`, `## Responsables` en 23/24 specs (commit `19879e6`) | SPEC-24 conserva tres `[completar]`; no hay tabla de reparto del Hito 1 |
| SDD | Parcial | 24 specs, **124 requisitos, 467 escenarios**, `openspec validate --specs` 24/24 | No existía documento de evidencia; `README`/`trazabilidad` dicen 123/449; `uso-ia.md` usa `--strict`, que falla 24/24 |
| Wireframes | No verificable | Enlace a Figma en README (agregado el 2026-10-16); design system y 3 propuestas UX son del Hito 2 | No hay PNG/PDF de wireframes en el repo; enlace no verificable sin cuenta |

### Hito 2 (25%)

| Criterio | Estado | Evidencia | Brecha |
|---|---|---|---|
| GitHub con evidencia de todos | Cumple | 7 cuentas con commits/PRs; tabla en `docs/evidencia-hito-2.md`; commits representativos verificados | Documento histórico habla de `main`; hoy `main` es placeholder y la rama viva es `development` |
| Diseño e implementación de BD | Cumple | `docs/modelo-datos.md`, MER, migración `0001`, modelos/adapters/tests | Sin drift relevante detectado |
| Mockups y design system | Parcial | `docs/design-system.md`, tokens/componentes, Figma en README | No hay export de mockups; el design system es de octubre |
| 3 propuestas UX | Cumple | `docs/propuestas-ux.md` | Enlazado desde README |

### Hito 3 (60% de la presentación parcial)

| Criterio | Estado | Evidencia | Brecha |
|---|---|---|---|
| Descripción del módulo | Cumple | README, `docs/producto/alcance.md`, 9 épicas/116 historias | Falta un resumen de presentación único |
| Diagramas de contexto/arquitectura | Cumple con reserva | `docs/arquitectura/c4.md` niveles 1–3 | La vista de despliegue no incluye Kong y dice “preview por PR” |
| Primer demo funcional | Parcial | `docs/casos-prueba-hito-3.md`, E2E en CI | No hay guion, capturas, video ni run de la fecha; el registro/sesión estaba roto al 2026-10-24 |
| Uso de IA | Parcial | `docs/uso-ia.md` | Afirmaciones falsas sobre OutputValidator, evals y rate limit |
| Integración vía API | Parcial | G5 certificado (`PED-2026-00095`, `REC-2026-0015`, `DEV-2026-0030`), G7 real desde el 6/11 | El acta G5 vive fuera del repo; en Hito 3 la integración era mock |
| Desplegado y funcionando | Parcial | `/health`, `/health/ready`, frontend, Kong | Catálogo 503/404 por G6; correo fake; adjuntos en volumen local |

### Hito 4 (25%)

| Criterio | Estado | Evidencia | Brecha |
|---|---|---|---|
| CI/CD (build, test, deploy) | Cumple | Runs `46191208312`/`46139308487`; Railway/Vercel; `Verify production` | No hay job `deploy` en Actions; H5-C3 abandonada |
| Diseño de APIs | Cumple | OpenAPI 47 rutas, `/docs`, contract tests, lock G7/G6/G2/G5 | Versión de API `0.1.0` sin política de versionado |
| Demo funcional | No cumple (evidencia) | Funcionalidades implementadas y E2E | No existe `docs/evidencia-hito-4.md` ni guion; en la demo de noviembre Ventas/Despacho eran fake |
| Seguridad auth | Parcial | Guards en 8 pantallas, `require_customer`, JWT/JWKS, 401 | #283 bypass, #284 devoluciones, #288 PII; CSP en `Report-Only` |

### Hito 5 (25%)

| Criterio | Estado | Evidencia | Brecha |
|---|---|---|---|
| CI/CD con seguridad | Cumple | CodeQL, Trivy, ZAP, Sonar, audits, contract/integration/E2E | H5-C3 abandonada; docs desactualizados |
| Integración | Cumple en CI; Parcial en producción | 44 contratos, 86 integración, 24 E2E; E2E real rojo | E2E real 2/3 falla; contratos usan `respx`, no llamadas vivas |
| Performance | Cumple | SLO, k6 `46146016505`, Lighthouse | `slo-performance.md` no registra el run paralelo |
| API Management y async | Cumple con P1 | Kong 3.9.5; outbox → RabbitMQ → consumidor | #283 bypass; catálogo roto; estado del consumidor no re-verificado al HEAD |

### Hito 6 (presentación final)

| Criterio | Estado | Evidencia actual | Brecha |
|---|---|---|---|
| Resumen funcional final | Parcial | README, `alcance.md`, `epicas.md`, `trazabilidad.md` | No hay resumen único con estado real/fake y límites |
| Arquitectura final | Parcial | ADR-0030/0031/0033; `modularizacion.md` | C4 sin Kong/consumer/observabilidad; índice ADR 29 vs 33 |
| OWASP ≥2 | Parcial | ZAP, CodeQL, Trivy, audits; 0 alertas | No hay informe con alcance/commit/mapeo OWASP; ZAP pasivo; #283/#284 abiertas |
| Demo final | No cumple | Casos de prueba y E2E | Sin guion, datos, fallback, ensayo ni capturas; G6 caído |
| Funcionalidades operativas | Parcial | G5 certificado; G7 real; contratos G6/G2 | G6 caído; SMTP fake; adjuntos local; #283/#284 |
| UI/UX mejorada | Parcial | Lighthouse antes/después; E2E mobile; 5 capturas | Faltan capturas antes/después, axe/WCAG y cerrar #209/#211 |
| Observabilidad/alertas | No cumple | `/health`, `/health/ready`, correlation, logs | Sin métricas, trazas, dashboard, alertas ni RUM |
| GitHub/miembros | Cumple con reserva | 7 cuentas con commits/PRs; `evidencia-hito-2.md` | Falta matriz de Hito 6 y milestone |

## 4. Bloqueos críticos

1. **G6 Productos caído** (P0): `api-gateway.calmgrass-...` devuelve “Azure Container App - Unavailable”; el catálogo responde 404/503. Bloquea home, chat, carrito y checkout.
2. **Gateway bypass #283** (P1): el backend público acepta tráfico directo; `GATEWAY_SHARED_SECRET` no está configurado en producción.
3. **Devoluciones #284** (P1): `POST /devoluciones` no valida titular, estado, plazo ni evidencia antes de G5.
4. **PII en logs #288** (P1): `FakeEmailSender` registra el correo completo.
5. **Evidencia H5 desactualizada** (P1): dice 7/9, H5-P3 pendiente y H5-F1 abierta; la realidad es 9/9, cerrada y PR #198 mergeado.
6. **Sin observabilidad/alertas** (Hito 6, 10%): solo health/logs; la caída de G6 se detecta por un workflow rojo.
7. **Sin demo final** (25%): no hay guion, datos, fallback ni ensayo.

## 5. Qué se actualizó en este cambio

- `docs/evidencia-hito-1.md`: evidencia consolidada del Hito 1.
- `docs/evidencia-hito-3.md` y `docs/evidencia-hito-4.md`: matrices de cierre y límites.
- `docs/evidencia-hito-6.md`: índice de evidencia y estado real de Hito 6.
- `odd/tasks/hito-6.md`: plan, owners, dependencias y criterios de aceptación.
- `docs/demo/guion-demo-final.md`: guion y fallback.
- `docs/seguridad/informe-pruebas-seguridad.md`: evidencias y mapeo OWASP.
- `docs/operacion/observabilidad-alertas.md`: estado real y mínimos propuestos.
- `docs/operacion/estado-produccion.md`: snapshot de producción.
- `docs/producto/resumen-funcional-final.md`: resumen de una página.
- `docs/evidencia-integracion-g5.md` y `g7.md`: actas saneadas y enlazables.
- `docs/ux/evidencia-ui-ux.md`: evidencia visual y pendientes WCAG.
- Correcciones en `docs/uso-ia.md`, `docs/evidencia-hito-5.md`, `docs/slo-performance.md`, `docs/evidencia-mecanismo-asincrono.md`, `docs/arquitectura/README.md`, `docs/arquitectura/c4.md`, `README.md`, `docs/producto/trazabilidad.md` y banners de vigencia en casos de prueba.

## 6. Orden recomendado

1. Restaurar G6 o aprobar fallback de catálogo (P0 demo).
2. Cerrar #283, #284 y #288; mergear #212/#213 y corregir #211.
3. Sincronizar `evidencia-hito-5.md`, `slo-performance.md`, `casos-prueba-hito-5.md` y `hito-5.md`.
4. Producir arquitectura final, informe OWASP, observabilidad y guion de demo.
5. Ensayar la demo con datos semilla y fallback; recién después abrir issues de implementación nueva.

## 7. Limitaciones de la auditoría

- No se accedió a los paneles de Railway/Vercel/Supabase ni al estado del consumidor; el estado se infiere de HTTP, CI y documentos.
- No se ejecutaron flujos autenticados, checkout ni devoluciones; no se leyeron `.env` ni secretos.
- El checkout local del backend estaba dos commits detrás; las verificaciones de código se contrastaron con `origin/development` y los runs.
- Las comprobaciones de producción son de un instante; G6 puede recuperarse o volver a fallar.
