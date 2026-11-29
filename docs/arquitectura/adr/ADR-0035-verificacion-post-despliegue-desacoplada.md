# ADR-0035 — Verificación post-despliegue desacoplada del gate de CI

- **Estado:** Propuesta
- **Fecha:** 2026-11-29
- **Decisores:** Mathias, David, Sebastian
- **Relacionado:** [`docs/ci-pipeline.md`](../../ci-pipeline.md), [`docs/operacion/despliegues-railway.md`](../../operacion/despliegues-railway.md), [`docs/operacion/estado-produccion.md`](../../operacion/estado-produccion.md), [`ADR-0020`](ADR-0020-despliegue-en-railway-vercel-y-supabase.md), [`ADR-0024`](ADR-0024-calidad-y-seguridad-en-el-pipeline.md), [`ADR-0033`](ADR-0033-pipeline-full-en-cada-run.md), issue [#298](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/298)

## Contexto

El 2026-11-28 el commit `ef195cb` desplegó el backend y el consumidor en Railway con estado `SUCCESS`; el CI del commit tenía 20 jobs verdes y `Verify production` pasó. El 2026-11-29 los workflows programados `Production health` y `Catalog warm-up` fallaron porque G6 Productos devolvía 503. Esos check runs quedaron asociados al commit y lo dejaron en rojo.

El problema no fue el build ni el despliegue: fue la **mezcla de tres cosas distintas** en el mismo estado:

1. El gate de merge (CI de PR).
2. El gate de despliegue (Railway `source.checkSuites=true` espera todos los check suites del commit).
3. El monitoreo de runtime (smoke y keep-alive programados).

Como Railway espera todos los check suites, un fallo de una dependencia externa puede dejar un deployment nuevo en `WAITING` o `SKIPPED` aunque el código esté verde. Además, `Verify production` solo comprobaba `/health` y OpenAPI, así que no detectaba el catálogo caído.

El flujo de referencia de PUC separa MR/CI, despliegue, smoke/DAST/E2E post-deploy y promoción manual, con verificación *fire-and-forget* y rollback por digest. Se toma como referencia de prácticas, no de plataforma.

## Decisión

1. **El gate de merge queda en el CI de PR.** Los checks requeridos no cambian: `test` + `Analyze (python)` en backend; `check` + `Analyze (javascript-typescript)` en frontend; `OpenSpec y enlaces` en specs.
2. **El despliegue de `development` sigue siendo el mecanismo de producción** (Railway nativo), serializado y con la regla “el más nuevo gana”.
3. **La verificación post-despliegue es un workflow separado y no bloqueante del deploy.** Comprueba `/health/ready`, catálogo, el 403 del gateway y el frontend. Si falla, publica el resultado, alerta y abre/actualiza una issue; no se convierte en check requerido.
4. **El monitoreo programado no decide el estado del commit.** `smoke.yml` y `warmup.yml` fallan, alertan y abren/actualizan una issue; no bloquean Railway ni el merge.
5. **Rollback documentado:** redeploy del deployment anterior en Railway y nueva verificación post-despliegue. Se prueba al menos una vez por trimestre.
6. **Evolución posterior, fuera del alcance del Hito 6:** staging con aprobación manual de producción, deploy por GitHub Actions con `needs`, build-once y promoción por digest, y E2E/DAST contra staging.

## Alternativas

| Alternativa | Ventaja | Costo/riesgo |
|---|---|---|
| Mantener todo como gate (estado actual) | Un solo lugar decide | Un fallo externo bloquea deploys y confunde el estado del commit; ya ocurrió con `ef195cb` |
| Desactivar `checkSuites` sin más | Quita el bloqueo | Se pierde el gate de CI para el deploy; no se recomienda solo |
| Mover el deploy a GitHub Actions con `needs: [test, Analyze]` | Gate explícito y separado | Requiere token de Railway y mantener el workflow; recomendado como paso 2 |
| Copiar el flujo completo de PUC (GitLab, Nx, Helm/K8s, GxP, 100 % cobertura) | Proceso maduro | No aplica a Railway/Vercel, un solo entorno y el alcance del curso |

## Consecuencias

- **Positivas:** el estado del commit refleja el CI; un fallo de G6 no bloquea un deploy; la verificación prueba dependencias reales; el monitoreo tiene un canal y un dueño.
- **Negativas:** dos workflows que mantener; el rollback sigue siendo manual; sin staging, la verificación se ejecuta sobre producción.
- **Riesgo:** si la alerta no tiene canal ni dueño, el fallo pasa inadvertido. Mitigación: issue automática y revisión diaria del run.
- **Compatibilidad:** no cambia contratos ni comportamiento de la aplicación; solo el proceso de verificación.

## Criterios de aceptación

- [ ] `verify-production.yml` comprueba `/health/ready`, catálogo, 403 del gateway y frontend.
- [ ] `smoke.yml` y `warmup.yml` no bloquean Railway y generan alerta/issue con run y URL.
- [ ] El deploy de `development` está serializado y el rollback está documentado y probado.
- [ ] `docs/ci-pipeline.md` y `docs/operacion/despliegues-railway.md` describen el flujo real.
- [ ] La decisión de staging/aprobación manual y build-once por digest queda registrada como evolución posterior o se implementa.
