# Observabilidad y alertas — estado y mínimo para Hito 6

> **Fecha de corte:** 2026-11-29.
> **Estado:** **No cumple** el criterio de observabilidad/alertas del Hito 6. Este documento describe lo que existe, lo que falta y el mínimo defendible.
> **Decisión propuesta:** [`ADR-0034`](../arquitectura/adr/ADR-0034-observabilidad-y-alertas.md) (Propuesta).

## 1. Lo que existe hoy

| Señal | Dónde | Cobertura | Limitación |
|---|---|---|---|
| Liveness | `GET /health` | Proceso vivo; publica `emailMode` y fakes | No toca la base ni G6; puede decir `ok` con catálogo caído |
| Readiness | `GET /health/ready` | `SELECT 1`; 503 si la DB falla | No cubre G6/G5/LLM/Kong |
| Correlación | `X-Correlation-Id` | Todas las respuestas; logs de acceso | No se propaga a todos los módulos externos |
| Logs | Railway/stdout | Acceso, outbox, auth, worker | Sin retención/consulta centralizada; #288 PII |
| Warm-up | `.github/workflows/warmup.yml` | Ping al catálogo cada 5 min | Falla en rojo; no hay alerta al equipo |
| Smoke | `smoke.yml` / `verify-production.yml` | `/health`, catálogo, OpenAPI | No cubre readiness/403/catálogo con datos |
| CI | GitHub Actions | Gates de calidad/seguridad | No es observabilidad de runtime |

**Incidente de referencia:** el 2026-11-29 G6 dejó de responder; `/health` siguió en 200 y el único indicador fue el warm-up rojo. No hay evidencia de que alguien recibiera una alerta.

## 2. Lo que falta

- Métricas de aplicación (RED/USE): tasa de error, latencia p50/p95/p99, throughput, saturación.
- Trazas distribuidas (frontend → Kong → API → G5/G6/G7 → DB/RabbitMQ).
- Dashboard operativo y de negocio (checkout, pagos, outbox, errores).
- Alertas con umbral, dueño y canal: 5xx, p95, readiness, catálogo/G6, outbox FAILED/DLQ, auth 401/429 anómalos.
- RUM / web-vitals (LCP, INP, CLS) por ruta.
- Retención y redacción de PII en logs.
- Runbook de incidente y postmortem.

## 3. Mínimo defendible para el Hito 6

| # | Alerta | Umbral propuesto | Dueño | Canal |
|---|---|---|---|---|
| A1 | Tasa de 5xx | > 1 % en 5 min | Backend on-call | Slack/email |
| A2 | Latencia p95 | > SLO del flujo (catálogo 800 ms, chat 6 s, checkout 1,5 s) | Backend on-call | Slack/email |
| A3 | Readiness | `/health/ready` != 200 durante 2 min | Plataforma | Slack/email |
| A4 | Catálogo / G6 | warm-up falla 2 veces seguidas o catálogo != 200 | Catálogo/plataforma | Slack/email |
| A5 | Outbox | FAILED > 0 o DLQ > 0; consumer sin heartbeat 5 min | Backend on-call | Slack/email |
| A6 | Auth | 401/429 > 3× baseline en 10 min | Seguridad/backend | Slack/email |

**Dashboard mínimo:** requests/errores/p95 por endpoint; checkout/pagos; outbox (pendientes, reintentos, FAILED, DLQ); salud de G5/G6/G7; errores frontend.

## 4. Implementación propuesta

1. **Errores:** Sentry en backend y frontend (o equivalente), con `environment`, release/commit y `correlationId`; scrubbing de PII.
2. **Trazas/métricas:** SDK OpenTelemetry en FastAPI/Next.js, export a Sentry/OTel compatible o al backend elegido; instrumentar httpx, SQLAlchemy, RabbitMQ.
3. **Infra:** usar métricas/logs nativos de Railway/Vercel como primera capa; no desplegar Prometheus/Grafana propio en el alcance del curso salvo decisión del owner.
4. **Alertas:** configurar A1–A6 en Sentry/Railway/GitHub Actions con dueño y canal; probar una alerta de prueba.
5. **RUM:** web-vitals en frontend, al menos LCP/INP/CLS por ruta.
6. **Runbook:** catálogo/G6, DB/readiness, outbox/DLQ, auth, rollback.
7. **Retención/privacidad:** 30 días para logs de aplicación; redactar correo/teléfono/token; no enviar PII a Sentry.

**Decisión pendiente:** aceptar el costo de Sentry/OTel o limitarse a Railway/Vercel + alertas de CI. Ver ADR-0034.

## 5. Evidencia que debe producirse

- Captura del dashboard con los paneles mínimos.
- Captura de una alerta disparada y notificada (prueba controlada).
- Enlace al run/consulta de métricas/trazas de un checkout.
- Runbook publicado y enlazado desde `docs/operacion/`.
- Documento de retención/redacción aprobado.

## 6. Runbook mínimo — catálogo/G6

1. Confirmar `GET /health` y `/health/ready`; no confiar solo en `/health`.
2. Probar `GET /api/v1/catalogo/productos?pagina=1&tamanio=10` directo, por Kong y por Vercel.
3. Verificar el host de G6 (`PRODUCTS_BASE_URL`); si responde “Container App is stopped/unavailable”, escalar a G6.
4. Si G6 no responde: activar el fallback acordado (`PRODUCTS_MODE=fake` solo en entorno controlado) o pausar la demo; no inventar datos.
5. Revisar `X-Correlation-Id`, logs de `mod_catalog` y latencia de Kong.
6. Registrar incidente, impacto y hora; abrir/actualizar la issue de G6.
7. Reintentar warm-up y confirmar 200 antes de reanudar la demo.

## 7. Criterio de cierre

- [ ] A1–A6 configuradas con dueño y canal.
- [ ] Dashboard con los paneles mínimos.
- [ ] Una alerta de prueba notificada y registrada.
- [ ] Runbook de catálogo/readiness/outbox publicado.
- [ ] Retención/redacción de PII definida.
- [ ] `docs/evidencia-hito-6.md` enlaza la evidencia.
