# Runbook: despliegues en Railway con Wait for CI

> **Estado verificado el 2026-11-27.** Este documento describe cómo se comporta **Wait for CI** en el
> entorno `production` de Railway, cómo diagnosticar un deployment `SKIPPED` y cómo recuperarlo sin
> desactivar el gate. No afirma que todos los servicios tengan la misma configuración: se revisa servicio
> por servicio con `railway environment config -e production --json`.
>
> Alcance: despliegues de `G3-Chatbot-backend` y `G3-Chatbot-consumer` en Railway. No cubre Vercel,
> la base de datos ni el broker; esos viven en sus propios runbooks.

## 1. Configuración actual

| Elemento | Estado (2026-11-27) |
|---|---|
| Rama desplegada | `development`; `main` es un placeholder de un commit y no se promueve |
| `source.checkSuites` | `true` en el entorno `production` de API y consumidor |
| Checks requeridos por la protección de rama | `test` + `Analyze (python)` ([ci-pipeline.md](../ci-pipeline.md)) |
| Comportamiento de Railway | Espera **todos** los check suites del commit, no solo los requeridos |
| Timeout de Railway | Si los workflows no terminan en ~2 h, el deployment puede quedar `SKIPPED` |
| Verificación post-deploy | `.github/workflows/verify-production.yml` (health y OpenAPI) |

## 2. Qué significa WAITING y SKIPPED

- `WAITING`: Railway creó el deployment y espera a que terminen los check suites de GitHub del commit.
- `SKIPPED`: al menos un check suite del commit terminó en fallo, o Railway agotó el timeout. El
  deployment no publica la imagen.
- Un workflow **programado** (por ejemplo `Daily production smoke` → `Production health`) se asocia al
  commit que era HEAD cuando se disparó. Si falla, “envenena” ese commit aunque el fallo sea externo al
  código desplegado.

Ejemplo real 1: el commit `5b670e8` quedó `SKIPPED` el 2026-11-26 porque el run programado
`Production health` falló sobre ese HEAD; el check `test` estaba verde.

Ejemplo real 2: el commit `ef195cb` desplegó backend y consumer en `SUCCESS` el 2026-11-28
(21:27 UTC). El 2026-11-29 los workflows programados `Production health` y `Catalog warm-up`
fallaron por G6 (503) y esos check runs quedaron asociados al commit. El código y el deploy
estaban bien; el rojo era de una dependencia externa. `Verify production` pasó porque solo
comprobaba `/health` y OpenAPI. Es el caso que justifica separar el monitoreo del gate
([#298](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/298)).

## 3. Diagnóstico

1. Identifica el commit y el deployment:
   ```bash
   gh api repos/Taller-SW-Web/G3-Chatbot-backend/deployments?per_page=5 \
     --jq '.[] | [.id,.environment,.ref,.created_at] | @tsv'
   ```
2. Lista los check suites del commit:
   ```bash
   gh api repos/Taller-SW-Web/G3-Chatbot-backend/commits/<sha>/check-runs \
     --jq '.check_runs[] | [.name,.status,.conclusion] | @tsv'
   ```
3. Compara con el HEAD actual de `development`:
   ```bash
   git fetch origin development
   git log -1 --format='%H %s' origin/development
   ```

## 4. Recuperación

**Caso A — el commit sigue siendo el HEAD de `development` y el fallo era transitorio o externo:**

1. Relanza el workflow que falló, no el deployment:
   ```bash
   gh workflow run smoke.yml --repo Taller-SW-Web/G3-Chatbot-backend --ref development
   ```
2. Espera a que el check suite termine en verde.
3. Redespliega el mismo commit desde Railway (Deployments → Redeploy) o deja que el siguiente push
   lo haga.

**Caso B — `development` ya avanzó:**

No relances el check del commit viejo: un `workflow_dispatch` evalúa el HEAD actual y el check rojo
queda pegado al commit anterior. Despliega un commit posterior; el deployment nuevo evaluará sus
propios check suites.

**Caso C — el deployment quedó `SKIPPED` por timeout de 2 h:**

Vuelve a lanzar el deployment del commit actual cuando los workflows estén verdes. Si el timeout se
repite, revisa la cola de runners y la duración de `test`/CodeQL antes de tocar Wait for CI.

## 5. Verificación post-despliegue

`verify-production.yml` corre después del deployment y **no** es un check requerido. Comprueba:

| Check | Comando | Esperado |
|---|---|---|
| Liveness | `curl -fsS .../health` | 200 `status=ok` |
| Readiness | `curl -fsS https://g3-chatbot-gateway-production.up.railway.app/health/ready` | 200 `database=up` (directo da 403 desde #283) |
| Catálogo | `curl -fsS "https://g3-chatbot-gateway-production.up.railway.app/api/v1/catalogo/productos?pagina=1&tamanio=1"` | 200 con productos; 503 = G6 caído |
| Gateway directo | `curl -o /dev/null -w "%{http_code}" .../api/v1/sesion/perfil` | 403 `GATEWAY_REQUIRED` (activo desde 2026-11-30) |
| Gateway health | `curl -fsS https://g3-chatbot-gateway-production.up.railway.app/health` | 200 |
| Frontend | `curl -o /dev/null -w "%{http_code}" https://g3-chatbot-frontend.vercel.app/` | 200 |

Reglas:

1. Si falla readiness o el frontend, el deployment se considera fallido: rollback.
2. Si falla solo el catálogo (G6), el backend sigue sano: se alerta y se abre/actualiza una issue; no se hace rollback del backend.
3. El resultado se publica en el run y se enlaza desde el issue del deployment; no se agrega un check requerido nuevo.

## 6. Rollback de Wait for CI

Desactivar Wait for CI es una **excepción de plataforma**, no una operación normal. Requiere aprobación
del owner de plataforma y debe registrarse en el issue o PR que la justifica.

1. Revisa la configuración actual:
   ```bash
   railway environment config -e production --json
   ```
2. En Railway, servicio → **Settings → Source → Wait for CI**, desactívalo solo para el servicio
   afectado.
3. Despliega y verifica `/health` y `/openapi.json`.
4. Vuelve a activarlo en cuanto el gate vuelva a estar verde; no lo dejes apagado.

## 7. Referencias

- [`ci-pipeline.md`](../ci-pipeline.md) — checks requeridos, full mode, gates y verificación post-despliegue.
- [`ADR-0035`](../arquitectura/adr/ADR-0035-verificacion-post-despliegue-desacoplada.md) — decisión de separar el monitoreo del gate.
- `G3-Chatbot-backend/.github/workflows/smoke.yml` — smoke programado de producción.
- `G3-Chatbot-backend/.github/workflows/verify-production.yml` — verificación post-deploy.
- Backend [#221](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/221) — activación de Wait for CI en el consumidor.
- Backend [#298](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/298) — monitoreo post-deploy vs gate de despliegue.
- [`evidencia-mecanismo-asincrono.md`](../evidencia-mecanismo-asincrono.md) — evidencia del outbox y del incidente.
