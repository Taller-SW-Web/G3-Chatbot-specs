# Observabilidad y alertas — estado y mínimo para Hito 6

> **Fecha de corte:** 2026-12-05 06:30 UTC.
> **Estado:** **Parcial**: métricas RED, salud de dependencias, verificación post-despliegue y alerta por issue. Faltan trazas, dashboard, RUM, métricas de outbox/DLQ y un canal externo (Slack/correo).
> **Decisión:** [`ADR-0034`](../arquitectura/adr/ADR-0034-observabilidad-y-alertas.md) (Propuesta). Se implementó la parte sin costo externo; Sentry/OTel queda pendiente.
> **Actualización 2026-12-05:** G6 volvió a responder (catálogo 200) y la alerta [#306](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/306) se abrió el 2026-11-29 y se cerró al recuperarse. `/metrics` es interno: 403 directo y sin ruta en Kong; se consulta con `X-Gateway-Secret` desde un scraper confiable.

## 1. Lo que existe hoy

| Señal | Dónde | Cobertura | Limitación |
|---|---|---|---|
| Liveness | `GET /health` | Proceso vivo; publica `emailMode` y fakes | No toca la base ni G6; puede decir `ok` con catálogo caído |
| Readiness | `GET /health/ready` | `SELECT 1`; 503 si la DB falla | No cubre G6/G5/LLM/Kong |
| Dependencias | `GET /health/dependencies` por Kong | G7/G6/G5 y G5-M2 con timeout de 1,5 s; 404 HTML del edge = `degraded`; siempre 200. **2026-12-05:** G6 `up` (HTTP 200), G5-M2 `timeout` por cold start | Probe de disponibilidad, no de contrato; G5-M2 puede dar timeout por cold start |
| Métricas | `GET /metrics` | Prometheus 0.0.4: requests por método/ruta/estado e histograma de latencia; tope de 500 series | **Interno:** 403 directo y sin ruta en Kong; requiere `X-Gateway-Secret` desde un scraper confiable. Por proceso (se reinicia al desplegar); sin outbox/DLQ, pool, CPU ni memoria; sin dashboard configurado |
| Correlación | `X-Correlation-Id` | Todas las respuestas; logs de acceso | No se propaga a todos los módulos externos |
| Logs | Railway/stdout | Acceso, outbox, auth, worker | Sin retención/consulta centralizada; #288 corregido (correo enmascarado) |
| Warm-up | `warmup.yml` | Ping al catálogo cada 5 min, modo monitor | Solo catálogo; abre/actualiza la issue, el cierre lo hace el smoke diario |
| Smoke | `smoke.yml` | Diario, modo monitor | No cubre outbox/DLQ |
| Verificación post-despliegue | `verify-production.yml` | Liveness, OpenAPI, readiness, catálogo, guardia del gateway y frontend | Catálogo y frontend solo alertan; guardia `ok` (403) desde #283 |
| Alertas | Issue `monitoreo-produccion` | Idempotente, con `correlationId`, hora, commit y run; #306 abierta y cerrada en el ciclo de G6 | Solo GitHub; sin Slack/correo |
| CI | GitHub Actions | Gates de calidad/seguridad | No es observabilidad de runtime |

**Incidente de referencia:** el 2026-11-29 G6 dejó de responder; `/health` siguió en 200. El warm-up pasó a modo monitor y abrió la issue [#306](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/306); la verificación post-despliegue reportó `degradado` sin bloquear el deployment.

## 2. Lo que falta

- Trazas distribuidas (frontend → Kong → API → G5/G6/G7 → DB/RabbitMQ).
- Dashboard operativo y de negocio (checkout, pagos, outbox, errores).
- Reglas A1 (5xx), A2 (p95), A5 (outbox) y A6 (auth) sobre las métricas ya expuestas.
- Métricas de outbox/DLQ, pool de conexiones, CPU y memoria.
- RUM / web-vitals (LCP, INP, CLS) por ruta.
- Canal externo (Slack/correo) y prueba de alerta notificada.
- Retención y redacción de PII en logs/trazas.
- Runbook de incidente y postmortem.

## 3. Alertas mínimas

| # | Alerta | Estado | Dónde / umbral | Dueño |
|---|---|---|---|---|
| A1 | Tasa de 5xx > 1 % en 5 min | ❌ Pendiente | Métrica `chatbot_http_requests_total{status=~"5.."}` disponible; falta regla | Backend on-call |
| A2 | Latencia p95 > SLO | ❌ Pendiente | Histograma `chatbot_http_request_duration_seconds` disponible; falta regla | Backend on-call |
| A3 | Readiness != 200 durante 2 min | ✅ Implementada | `verify-production` (gate) y `smoke` (issue) | Plataforma |
| A4 | Catálogo/G6 != 200 | ✅ Implementada y probada | `warmup` cada 5 min + `smoke` + `verify-production` → issue #306 (abierta 2026-11-29, cerrada 2026-12-05 al volver G6) | Catálogo/plataforma |
| A5 | Outbox FAILED/DLQ o consumer sin heartbeat | ❌ Pendiente | Requiere métrica/consulta nueva | Backend on-call |
| A6 | 401/429 > 3× baseline | ❌ Pendiente | Métrica de requests disponible; falta regla | Seguridad/backend |

**Dashboard mínimo:** requests/errores/p95 por endpoint; checkout/pagos; outbox (pendientes, reintentos, FAILED, DLQ); salud de G5/G6/G7; errores frontend.

## 4. Implementación

**Hecho (2026-11-30):**

1. `GET /metrics` en proceso, sin exporter ni dependencias nuevas; etiqueta `route` con la plantilla resuelta (`/api/v1/pedidos/{pedido_id}`), `<unmatched>` y `<overflow>`.
2. `GET /health/dependencies` read-only, en paralelo y con timeout corto; no expone URLs, tokens ni mensajes de driver.
3. `scripts/ci/production_checks.py` con modos `gate` y `monitor`; `verify-production` valida readiness/catálogo/guardia/frontend y `smoke`/`warmup` solo alertan.
4. Alerta idempotente en la issue `monitoreo-produccion`, con `GITHUB_TOKEN` y sin secretos nuevos.
5. Runbook de catálogo/G6 y checklists en [`operacion/observabilidad.md`](https://github.com/Taller-SW-Web/G3-Chatbot-backend/blob/development/docs/operacion/observabilidad.md) del backend.

**Pendiente (decisión ADR-0034):** Sentry/OTel, dashboard, RUM, A1/A2/A5/A6 y canal externo. No se despliega Prometheus/Grafana propio en el alcance del curso.

## 5. Evidencia

- Verificación post-despliegue automática (`7fee422`): run [46337363514](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46337363514) — liveness/OpenAPI (49 paths por Kong)/readiness/frontend `ok`, catálogo `failed` (solo warning), guardia `ok` (403), run verde.
- Verificación manual del mismo flujo: run [46329467799](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46329467799) — verde.
- Warm-up en modo monitor: run [46337394026](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46337394026) — verde.
- Guardia del gateway (`#283`, `#308`): directo `/api/v1/sesion/perfil` y `/openapi.json` → 403; por Kong → 401/200. `gateway_guard` pasó de `warn` a `ok`.
- **2026-12-05, recuperación de G6:** catálogo y promociones por el gateway → **200** con datos; `/health/dependencies` por Kong → **200** con G6 `up` (HTTP 200), G7/G5 `up` y G5-M2 `timeout` por cold start. La issue #306 se cerró.
- `/metrics`: **403** directo y **404** por Kong (no hay ruta); es un endpoint interno y se consulta con `X-Gateway-Secret` desde un scraper confiable. La evidencia de su contenido es el test `tests/unit/shared/test_http_metrics.py` y el contrato Prometheus 0.0.4.
- Alerta real: issue [#306](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/306) abierta por el catálogo 503.
- `GET /metrics` en producción devuelve `text/plain; version=0.0.4` con `chatbot_http_requests_total` y `chatbot_http_request_duration_seconds`.
- `GET /health/dependencies` devuelve `{"status":"degraded"}` con `security: up`, `products: unreachable`, `sales: up`, `postventa: timeout` (2026-11-30 00:32 UTC).

## 6. Runbook mínimo — catálogo/G6

1. Confirmar `GET /health` directo (exento) y `/health/ready` por Kong; el directo responde 403 desde #283.
2. Consultar `GET /health/dependencies` y `GET /metrics` para separar caída de G6 de un fallo del backend.
3. Probar `GET /api/v1/catalogo/productos?pagina=1&tamanio=10` directo, por Kong y por Vercel.
4. Verificar el host de G6 (`PRODUCTS_BASE_URL`); si responde “Container App is stopped/unavailable” o 404 HTML, escalar a G6.
5. Si G6 no responde: activar el fallback acordado (`PRODUCTS_MODE=fake` solo en entorno controlado) o pausar la demo; no inventar datos.
6. Revisar `X-Correlation-Id`, logs de `mod_catalog` y latencia de Kong.
7. Registrar incidente, impacto y hora; abrir/actualizar la issue de G6 y la issue `monitoreo-produccion`.
8. Reintentar warm-up y confirmar 200 antes de reanudar la demo.

## 7. Criterio de cierre

- [x] A3 y A4 con dueño y canal (issue de GitHub).
- [ ] A1, A2, A5 y A6 con umbral, dueño y canal.
- [ ] Dashboard con los paneles mínimos.
- [ ] Canal externo y una alerta de prueba notificada.
- [x] Runbook de catálogo/readiness publicado.
- [x] `/metrics` y `/health/dependencies` en producción.
- [ ] Retención/redacción de PII definida.
- [ ] `docs/evidencia-hito-6.md` enlaza la evidencia.
