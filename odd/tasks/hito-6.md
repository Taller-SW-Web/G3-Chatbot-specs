# Hito 6: Presentación final del Proyecto

> **Estado:** plan de cierre creado el 2026-11-29 a partir de la auditoría de Hitos 1–5 y de la preparación del Hito 6.
> **Rama de trabajo:** `development`. `main` es un placeholder de un commit con solo `README.md`; no se promueve.
> **Regla:** primero se actualiza la evidencia y las specs; después se abren las issues de implementación. No se crean issues de código para un comportamiento que aún no está definido en una spec.

## Objetivo

Cerrar el proyecto con evidencia presentable de los ocho criterios de la rúbrica del Hito 6:

1. Resumen funcional final de todo el proyecto (10 %).
2. Arquitectura final actualizada (10 %).
3. Evidencias de pruebas de seguridad y desarrollo seguro OWASP, al menos 2 (15 %).
4. Demo funcional final (25 %).
5. Funcionalidades operativas e integradas con otros módulos (15 %).
6. Evidencia de interfaz de usuario y experiencia de usuario mejorada (10 %).
7. Evidencias de implementación de observabilidad y alertas (10 %).
8. Repositorio GitHub actualizado y con evidencia de uso de los integrantes.

## Estado de partida (2026-11-29)

| Criterio | Estado | Brecha principal |
|---|---|---|
| Resumen funcional final | Parcial | No hay documento único de estado operativo, fallback y límites |
| Arquitectura final | Parcial | C4 sin Kong en la vista de despliegue; índice de ADR desactualizado |
| OWASP / seguridad | Parcial | Herramientas en CI, pero sin informe mapeado; #283, #284 y #288 abiertas |
| Demo final | No cumple | Sin guion, datos, fallback ni ensayo; G6 caído en producción |
| Funcionalidades integradas | Parcial | G5/G7 reales; G6 caído; SMTP `fake`; adjuntos `local` |
| UI/UX mejorada | Parcial | Lighthouse sólido; faltan capturas antes/después y WCAG manual |
| Observabilidad y alertas | No cumple | Solo `/health`, `/health/ready`, logs y warm-up; sin métricas/alertas |
| GitHub / integrantes | Cumple con reserva | 7 cuentas con commits; falta matriz de Hito 6 y aclarar roster 6/7 |

## Tareas

### Fase 0: contención de la demo

| ID | Responsable sugerido | Repo | Prioridad | Tarea | Criterio de cierre |
|---|---|---|---|---|---|
| H6-00 | Mathias + Sonny | backend / G6 | P0 | Restaurar G6 o cambiar `PRODUCTS_BASE_URL`; verificar catálogo directo, por Kong y por Vercel | `GET /api/v1/catalogo/productos` 200 con productos; `promociones` 200; warm-up verde |
| H6-01 | Sonny | backend | P0 | Evitar que un 404/HTML de G6 se propague como `RECURSO_NO_ENCONTRADO`; responder 503/degradado y activar fallback documentado | Test de colección con G6 caído → 503 `SERVICIO_NO_DISPONIBLE`, no 404 |
| H6-02 | Sebastian | backend | P0 | Cerrar #283: `GATEWAY_SHARED_SECRET` en Kong y backend, fail-closed, `/health` y `/health/ready` exentos o por Kong | Directo `/api/v1/*` sin secreto → 403 `GATEWAY_REQUIRED`; por Kong → 200 |
| H6-03 | Sonny | backend | P0 | Cerrar #284 y #286: doble barrera de devoluciones y replays de idempotencia por cliente | Pedido ajeno/no entregado/fuera de plazo/sin evidencia → 404/409/400 sin llamar a G5; misma clave de otro cliente → 404 |
| H6-04 | Mathias | backend | P0 | Cerrar #288: no registrar el correo completo en `FakeEmailSender` | Ningún log contiene correo completo; test con `caplog` |
| H6-05 | Sebastian | backend | P1 | Cerrar #287 y #289: cookies en refresh inválido y límite de uploads antes de leer todo | 401 con `Set-Cookie` Max-Age=0; archivo >5 MB rechazado sin materializar |
| H6-06 | Sebastian | backend | P1 | Cerrar #285: `Verify production` comprueba `/health/ready`, catálogo y 403 directo | Workflow falla si readiness/catálogo/403 fallan; verde con producción sana |

### Fase 1: evidencia y specs (primero)

| ID | Responsable sugerido | Repo | Prioridad | Entregable |
|---|---|---|---|---|
| H6-D1 | Mathias + David | specs | P0 | `docs/evidencia-hito-6.md` con los 8 criterios, enlaces y “No verificable” explícito |
| H6-D2 | Mathias + David | specs | P0 | `docs/producto/resumen-funcional-final.md` con 24 capacidades, estado real/fallback, URLs y límites |
| H6-D3 | Sebastian + Mathias | specs | P0 | `docs/arquitectura/final.md` + `c4.md` actualizado (Kong, consumidor, CloudAMQP, Storage, observabilidad); índice de ADR con 35 entradas (0001–0035) |
| H6-D4 | Sebastian + David | specs | P0 | `docs/seguridad/informe-pruebas-seguridad.md` con ≥2 pruebas, OWASP Top 10, runs y riesgos residuales |
| H6-D5 | Nikol + Diego | specs | P0 | `docs/demo/guion-demo-final.md`: 8–10 min, datos, URLs, fallback G6/G5/G7/LLM, preflight y ensayo |
| H6-D6 | Mathias + David | specs | P0 | `docs/operacion/observabilidad-alertas.md` + ADR-0034 propuesto: señales, umbrales, owners, canal y runbook |
| H6-D7 | Diego + Nikol | specs | P1 | `docs/ux/evidencia-ui-ux.md`: capturas antes/después, Lighthouse, axe/WCAG 2.2 AA y estado de #209/#211 |
| H6-D8 | Nikol | specs | P1 | `docs/evidencia-github-miembros.md`: matriz por cuenta GitHub, commits/PRs y roster 6/7 |
| H6-D9 | Nikol | specs | P1 | `docs/evidencia-hito-1.md`: arquitectura, matriz funcionalidad→integrante, SDD 24/124/467, wireframes |
| H6-D10 | Nikol | specs | P1 | `docs/evidencia-hito-3.md`: descripción, C4, demo, IA, integración API y nube |
| H6-D11 | Nikol | specs | P1 | `docs/evidencia-hito-4.md`: CI/CD, OpenAPI 47 paths, demo y auth |
| H6-D12 | Mathias + David | specs | P1 | Actualizar `evidencia-hito-5.md`, `casos-prueba-hito-5.md`, `slo-performance.md` y `hito-5.md` al estado del 29/11 |

### Fase 2: seguridad y operación

| ID | Responsable sugerido | Repo | Prioridad | Tarea |
|---|---|---|---|---|
| H6-S1 | Sebastian | backend | P1 | Informe de seguridad: ZAP + CodeQL/Trivy/SCA, mapeo OWASP, prueba de auth/IDOR con dos clientes |
| H6-S2 | Mathias | backend | P1 | Observabilidad mínima: `/metrics` o equivalente, dashboard, alertas de 5xx/p95/readiness/catálogo/outbox/DLQ |
| H6-S3 | Mathias | backend | P2 | SMTP real o excepción ratificada; `ATTACHMENT_STORAGE=supabase` o excepción con dueño/fecha |
| H6-S4 | Sebastian | backend | P2 | Cerrar #297: `performance.yml` enlaza `docs/slo-performance.md` en `development`, no `main`, y el warm-up alerta |
| H6-S5 | Nikol | frontend | P2 | E2E-07 determinista sin `test.skip` condicional por variantes |
| H6-S6 | Sebastian | backend | P1 | Cerrar #298: separar monitoreo del gate de despliegue, verificación post-deploy real (readiness, catálogo, gateway) y rollback documentado |

### Fase 3: demo y cierre

| ID | Responsable sugerido | Repo | Prioridad | Tarea |
|---|---|---|---|---|
| H6-Q1 | Nikol + Diego | specs | P0 | Guion final y ensayo con datos semilla; fallback si G6/G5/G7/LLM fallan |
| H6-Q2 | Mathias + David | specs | P0 | Evidencia final de la demo: capturas/video, IDs de pedido/reclamo, URLs y fecha |
| H6-Q3 | Mathias + David | specs | P0 | Revisión de coherencia final: README, C4, evidencia, issues y estado de producción |

## Criterios de aceptación del Hito 6

- [ ] Los 8 criterios de la rúbrica tienen un enlace a evidencia verificable; lo no verificable está declarado.
- [ ] `docs/evidencia-hito-6.md` enlaza `resumen-funcional-final`, `arquitectura/final`, `seguridad/informe-pruebas-seguridad`, `demo/guion-demo-final`, `operacion/observabilidad-alertas` y `ux/evidencia-ui-ux`.
- [ ] El catálogo responde 200 directo, por Kong y por Vercel; el warm-up está verde.
- [ ] #283, #284 y #288 están cerradas o tienen una mitigación documentada y aceptada antes de la demo.
- [ ] La demo se ejecutó al menos una vez con datos semilla y tiene plan B documentado.
- [ ] El informe de seguridad mapea al menos 2 pruebas a OWASP Top 10 y declara las limitaciones de ZAP/CodeQL/SCA.
- [ ] Observabilidad: al menos readiness, catálogo, 5xx y outbox tienen una alerta o un runbook con umbral y dueño.
- [ ] Las issues de Hito 6 tienen milestone, dueño, prioridad y dependencia; no hay issues paraguas.
- [ ] `npx @fission-ai/openspec@2.2.0 validate --specs` y `python scripts/check_links.py` pasan.

## Riesgos y bloqueos

- **G6 Productos** es externo y está caído; sin él no hay demo de catálogo. Mitigación: restaurar, cambiar URL o grabar evidencia con fallback `fake` declarado.
- **G5** puede tener cold start; precalentar antes de la demo.
- **SMTP** en `fake`: el correo de confirmación no se envía; usar usuario ya verificado o declarar la limitación.
- **Adjuntos** en `local` sobre volumen efímero: riesgo de pérdida; cerrar Supabase o ratificar la excepción.
- **Tiempo:** priorizar H6-00 a H6-06 y D1–D6; el resto puede ir en paralelo.
