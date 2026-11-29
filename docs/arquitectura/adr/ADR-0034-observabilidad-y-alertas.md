# ADR-0034 — Observabilidad y alertas mínimas del Canal Chatbot

- **Estado:** Propuesta
- **Fecha:** 2026-11-29
- **Decisores:** Mathias, David, Sebastian
- **Relacionado:** [`docs/operacion/observabilidad-alertas.md`](../../operacion/observabilidad-alertas.md), [`docs/evidencia-hito-6.md`](../../evidencia-hito-6.md), [`ADR-0020`](ADR-0020-despliegue-en-railway-vercel-y-supabase.md), [`ADR-0030`](ADR-0030-rabbitmq-como-mecanismo-asincrono-del-outbox.md)

## Contexto

Hoy la operación se apoya en `/health`, `/health/ready`, `X-Correlation-Id` y logs. No hay métricas de aplicación, trazas, dashboard ni alertas con dueño y canal. La caída de G6 del 2026-11-29 se detectó solo porque el workflow `Catalog warm-up` quedó rojo; `/health` siguió en 200. El Hito 6 exige evidencia de observabilidad y alertas (10 %).

## Decisión propuesta

Adoptar un mínimo de observabilidad **antes de la presentación**:

1. **Errores:** Sentry (SaaS) en backend y frontend, con release/commit, `environment` y `correlationId`; scrubbing de PII.
2. **Métricas/trazas:** SDK OpenTelemetry en FastAPI/Next.js, export a Sentry/OTel compatible o al backend elegido; instrumentar httpx, SQLAlchemy y RabbitMQ.
3. **Infra:** usar métricas/logs nativos de Railway/Vercel como primera capa; no desplegar Prometheus/Grafana propio en el alcance del curso salvo decisión del owner.
4. **Alertas:** cinco mínimas (5xx, p95, readiness, catálogo/G6, outbox/DLQ) con dueño y canal (Slack/email).
5. **RUM:** web-vitals (LCP/INP/CLS) en frontend, al menos por ruta principal.
6. **Runbook:** catálogo/G6, readiness/DB, outbox/DLQ, auth y rollback.

## Alternativas

| Alternativa | Ventaja | Costo/riesgo |
|---|---|---|
| Solo Railway/Vercel + workflows | Cero costo nuevo; rápido | Poca visibilidad; sin trazas ni alertas ricas |
| Sentry + OTel (propuesta) | Errores/trazas listos; buen ROI | Costo/plan; requiere scrubbing y configuración |
| Prometheus + Grafana self-hosted | Control total | Operación y costo; excede el alcance del curso |
| Solo logs + health | Mínimo esfuerzo | No cumple el criterio de observabilidad/alertas |

## Consecuencias

- **Positivas:** evidencia presentable, detección de incidentes, trazabilidad end-to-end, base para SLO.
- **Negativas:** costo de SaaS, configuración y mantenimiento, riesgo de PII en telemetría; requiere disciplina de scrubbing y retención.
- **Privacidad:** no enviar correos, tokens, tarjetas ni documentos; `correlationId` en lugar de datos personales.
- **Retención:** 30 días para logs/trazas de aplicación; ajustar al plan.

## Criterios de aceptación

- [ ] Sentry/OTel operativo en backend y frontend, con release/commit.
- [ ] Dashboard con requests/errores/p95, checkout, outbox y salud de G5/G6/G7.
- [ ] A1–A6 configuradas con umbral, dueño y canal.
- [ ] Una alerta de prueba notificada y registrada.
- [ ] Runbook y retención/redacción publicados.
- [ ] `docs/operacion/observabilidad-alertas.md` y `docs/evidencia-hito-6.md` enlazan la evidencia.
