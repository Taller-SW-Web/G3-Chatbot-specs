# Pipeline de CI en GitHub

> **Actualización 2026-11-29:** las cifras de tests de este documento pueden ser históricas. Runs vigentes: backend [46191208312](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46191208312) (2 013 unitarias, 87 de integración), frontend [46139308487](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/actions/runs/46139308487) (978 unitarias, 26 E2E), specs [46134781778](https://github.com/Taller-SW-Web/G3-Chatbot-specs/actions/runs/46134781778).

Este documento describe el pipeline vigente de los tres repositorios. La ejecución full está decidida en [ADR-0033](arquitectura/adr/ADR-0033-pipeline-full-en-cada-run.md); el alcance y el costo original siguen explicados en [ADR-0032](arquitectura/adr/ADR-0032-pipeline-ci-por-alcance.md), y el gate de herramientas/seguridad en [ADR-0024](arquitectura/adr/ADR-0024-calidad-y-seguridad-en-el-pipeline.md).

## Reglas comunes

- **Full en cada PR/push:** `scope` calcula el diff solo para el reporte y para `sonar_sources_changed`; no decide qué jobs corren. Todos los jobs de código se ejecutan en cada evento.
- **Checks requeridos:** `test` + `Analyze (python)` en backend; `check` + `Analyze (javascript-typescript)` en frontend; `OpenSpec y enlaces` en specs.
- **Cancelación:** un push nuevo a un PR cancela el run anterior. Los runs de `push` y `schedule` no se cancelan entre sí.
- **Gates de PR:** `specs` y `dependency-review` solo tienen sentido en PR; en `push` corren y terminan verdes con un no-op explícito, para que no aparezcan como `skipped`.
- **Notificación:** `notify` corre siempre. En fallo publica/actualiza el comentario con jobs y logs; en éxito actualiza el mismo comentario a “CI recuperado”.
- **Sonar:** el gate de la UI mantiene las condiciones globales (cobertura ≥ 80 %, duplicación ≤ 3 %, blocker/critical = 0 y hotspots revisados). El pipeline aplica el gate de *new code*: en PR bloquea `MINOR+`, exige cobertura/duplicación nuevas cuando el PR toca `src/` y falla cerrado si faltan las medidas.
- **Sin secretos nuevos:** `SONAR_TOKEN` existe en Actions y en Dependabot para backend/frontend; `GITHUB_TOKEN` es automático.
- **Ramas protegidas:** `development` exige los checks anteriores, rama actualizada, conversación resuelta, sin force push/borrado y `enforce_admins`. Los PRs de forks requieren aprobación (`all_external_contributors`).
- **Supply-chain:** todas las acciones están fijadas por SHA y `sha_pinning_required=true`.
- **`workflow_dispatch`:** en backend/frontend solo se permite en `development`; siempre corre full.

## Backend

```text
scope
  ├─ validate (ruff, mypy, módulos, OpenAPI, import) ── reporte 90 días
  ├─ contract (OpenAPI fijados de G7/G6/G2/G5)
  ├─ unit-tests (suite completa, cobertura)
  ├─ integration-tests (matriz por shard: PostgreSQL + RabbitMQ por leg)
  │     └─ coverage-merge
  ├─ docker (hadolint, Trivy fs, build backend/gateway, Trivy imágenes)
  ├─ security (pip-audit)
  ├─ dast (OWASP ZAP)
  ├─ gateway-integration (Kong OSS)
  ├─ dependency-review (PR; push no-op)
  ├─ specs (PR; push no-op)
  └─ sonar ── test (agregador)
notify (siempre: fallo o recuperado)
```

- Los shards de integración se generan con `fromJSON(needs.scope.outputs.integration_shards)`. Como el modo es full, se ejecutan todos: `mod_catalog`, `mod_chat`, `mod_checkout`, `mod_orders` y `core`.
- El shard `core` ejecuta todos los `tests/integration/test_*.py` raíz; los tests de Kong se saltan si no hay `GATEWAY_TEST_URL` y el job `gateway-integration` los ejecuta con Kong.
- `coverage-merge` combina los `.coverage.<shard>` y publica `coverage-integration.xml`.
- Docker escanea también la imagen backend, no solo la de gateway.
- `contract` fija los OpenAPI de G7/G6/G2/G5 en `tests/contract` y es bloqueante; el drift semanal vive en `contract-drift.yml`.
- Las evals H5-E1 viven en el workflow aparte `evals.yml` (manual o nocturno, environment `evals`); requieren `LLM_API_KEY` y no participan del gate de PR.

## Frontend

```text
scope
  ├─ validate (eslint, tsc, modules:check, tests de scope y helpers)
  ├─ unit-tests (561 tests, cobertura)
  ├─ build (next build)
  ├─ lighthouse (Lighthouse CI mobile: LCP/TBT/CLS, peso y accesibilidad)
  ├─ security (pnpm audit)
  ├─ e2e (stack real con backend fake)
  ├─ dependency-review (PR; push no-op)
  ├─ specs (PR; push no-op)
  └─ sonar ── check (agregador)
notify (siempre: fallo o recuperado)
```

No hay `nx affected`: el build de Next.js es monolítico. El job `validate` agrupa lint, tipos y `modules:check`; `pnpm test` vive en `unit-tests`.

## Specs

`OpenSpec y enlaces` ejecuta OpenSpec y `scripts/check_links.py`. Si falla en un PR, `notify` publica el enlace al run; en push no hay PR y solo deja evidencia en el summary.

## SonarCloud

- El escaneo espera el quality gate (`-Dsonar.qualitygate.wait=true` pasado por el workflow).
- La UI del gate “G3 Chatbot” conserva las condiciones globales: cobertura ≥ 80 %, duplicación ≤ 3 %, blocker/critical = 0 y hotspots revisados al 100 %. SonarCloud no expone una definición de *new code period* para estos proyectos vía API, así que el gate de new code se aplica en el pipeline, no en la UI.
- El pipeline consulta `/api/issues/search` y `/api/measures/component`; en PR bloquea `MINOR+`, y si el PR toca `src/` exige que Sonar publique `new_lines`/`new_lines_to_cover`; en push usa `CRITICAL` para no bloquear el deploy por deuda `MAJOR` heredada.
- Un cambio en `sonar-project.properties` requiere `ci:sonar-config` y revisión de owner.
- Los helpers con token se ejecutan desde el commit base cuando existe; el PR de bootstrap usa su copia una vez.

## Despliegue y verificación post-despliegue

El CI valida el código; **no demuestra que el runtime esté sano**. La verificación de producción vive en workflows separados y no forma parte del gate de PR ([ADR-0035](arquitectura/adr/ADR-0035-verificacion-post-despliegue-desacoplada.md), issue [#298](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/298)).

### Caso `ef195cb` (2026-11-28/29)

| Capa | Resultado |
|---|---|
| CI del commit | ✅ run [46191208312](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46191208312): 20 jobs verdes |
| Railway backend | ✅ deployment `03e1645a-87de-4736-9d04-1595cde41e41` en `SUCCESS`; 1/1 réplica; `/health` 200 |
| Railway consumer | ✅ deployment `c2a27f62-99e2-44c1-82f7-06ef14197653` en `SUCCESS` |
| Railway gateway | ⏭️ `SKIPPED` por `watchPatterns=/gateway/**`; el commit no tocó `gateway/` |
| `Verify production` | ✅ run [46191664178](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46191664178): solo `/health` y OpenAPI |
| `Daily production smoke` | ❌ run [46298066882](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46298066882): catálogo 503 |
| `Catalog keep-alive` | ❌ runs de 03:38, 12:37, 16:43 y 20:54 UTC: catálogo 503 |

El commit quedó en rojo por el **monitoreo**, no por el despliegue. `/health` y `/health/ready` siguieron en 200; el que no respondía era G6 Productos. El CI de PR usa módulos fake/respx y no puede detectar una dependencia externa caída.

### Regla: el monitoreo no es un gate de despliegue

- `smoke.yml` y `warmup.yml` son **monitoreo**: fallan, alertan y crean/actualizan una issue; no deben bloquear un deployment ni decidir el estado del commit.
- `verify-production.yml` es **verificación post-despliegue**: comprueba `/health/ready`, catálogo, el 403 del gateway y el frontend. Corre después del deployment y no espera un check requerido.
- Los checks requeridos de `development` no cambian: `test` + `Analyze (python)` en backend; `check` + `Analyze (javascript-typescript)` en frontend; `OpenSpec y enlaces` en specs.
- Railway espera **todos** los check suites del commit cuando `source.checkSuites=true`. Mientras se mantenga el deploy nativo, un workflow programado que falle puede dejar un deployment en `WAITING`/`SKIPPED`; ver [`operacion/despliegues-railway.md`](operacion/despliegues-railway.md).

### Flujo objetivo

| Etapa | Qué corre | Bloquea |
|---|---|---|
| PR | CI full + gates de contrato, seguridad y Sonar | Merge |
| Merge a `development` | Deploy de backend y consumer; gateway solo si cambia `gateway/` | Nada: el deploy es el siguiente paso |
| Post-despliegue | `/health/ready`, catálogo, 403 del gateway, frontend | No bloquea el deploy; si falla, alerta e issue |
| Monitoreo programado | Smoke diario y keep-alive del catálogo | No bloquea; alerta e issue |
| Rollback | Redeploy del deployment anterior + verificación post-despliegue | Runbook |

**Evolución posterior (fuera del Hito 6):** staging con aprobación manual de producción, deploy por GitHub Actions con `needs`, build-once y promoción por digest, y E2E/DAST contra staging. Se adoptan del flujo de referencia de PUC la separación CI/despliegue/verificación, el smoke post-deploy, la alerta/issue automática y el rollback; **no** se copian GitLab, Nx, Helm/Kubernetes, GxP, cobertura 100 %, 28 imágenes ni network policies.

## Verificación local (para colaboradores)

El CI corre full: un PR de documentación también ejecuta tests, Docker, DAST, gateway y Sonar. Para reproducir los gates:

Backend:

```bash
python scripts/ci/run_validators.py
pip install openapi-spec-validator==0.9.0
openapi-spec-validator docs/openapi.json
pytest tests/unit -q

# Integración: PostgreSQL 18 + RabbitMQ locales
alembic upgrade head
TEST_DATABASE_URL=postgresql+asyncpg://postgres:postgres@localhost:5432/chatbot_test \
RABBITMQ_TEST_URL=amqp://guest:guest@localhost:5672/ \
pytest tests/integration -q

# Qué va a correr el CI (siempre full)
python scripts/ci/scope.py --base origin/development --event pull_request --json
```

Frontend:

```bash
OPENAPI_PATH=../G3-Chatbot-backend/docs/openapi.json \
  node scripts/ci/run-validators.mjs
node scripts/ci/scope.mjs --base origin/development --event pull_request --json
```

En PowerShell, define `OPENAPI_PATH` en una línea aparte antes de invocar Node.

> **Windows:** `test_consumer_entrypoint.py::test_sigterm_stops_the_consumer_and_returns_cleanly` falla porque `asyncio` no implementa `add_signal_handler` allí; el CI usa Ubuntu. Usa WSL o deselecciona ese test:
>
> `pytest tests/unit -q --deselect tests/unit/test_consumer_entrypoint.py::test_sigterm_stops_the_consumer_and_returns_cleanly`

No necesitas `SONAR_TOKEN` localmente: Sonar se ejecuta solo en CI. Tampoco necesitas credenciales de Railway, Vercel ni del broker; los tests de integración usan contenedores locales.

## Artefactos y retención

| Artefacto | Retención |
|---|---|
| `validation-report` | 90 días |
| `coverage-unit` / `coverage-frontend` | 7 días |
| `coverage-integration` | 7 días |
| `sonar-gate-reports` | 30 días |
| `ci-failure-report` | 30 días |
| `dast-zap-report` | 7 días |
| `playwright-artifacts` | 7 días |
| `lighthouse-reports` | 7 días |

## Dependabot y forks

- Los PRs de Dependabot usan el Dependabot secret `SONAR_TOKEN`, configurado en backend y frontend. Si falta, Sonar falla cerrado.
- Los PRs de fork no reciben secretos: el PR original no puede quedar verde; un maintainer recrea el cambio en una rama del repo base, valida ahí y mergea ese PR.
- No se usa `pull_request_target` para ejecutar código del PR con secretos.
