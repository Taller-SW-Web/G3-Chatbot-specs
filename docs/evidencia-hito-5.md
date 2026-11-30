# Evidencia del Hito 5

> Tarea **H5-I3** de [`odd/tasks/hito-5.md`](../odd/tasks/hito-5.md), issue [#61](https://github.com/Taller-SW-Web/G3-Chatbot-specs/issues/61).
> Fecha de corte: **2026-11-27** (UTC). Entorno de referencia: `development` en backend, frontend y specs; producción sobre `development`.

> [!IMPORTANT] Actualización 2026-11-30 (estado vigente)
> El cuerpo de este documento conserva el corte del **2026-11-27** como evidencia histórica. Los bloques marcados **Histórico 2026-11-27** no son el estado actual. Estado verificado al **2026-11-30**:
>
> | Tema | Estado al 2026-11-27 | Estado vigente verificado |
> |---|---|---|
> | Evals | 7/9; #175/#258 abiertos | **9/9, 0 skipped** con `gpt-6-luna`; run [46166152507](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46166152507); backend [#175](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/175) y [#258](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/258) cerradas |
> | H5-P3 | Pendiente; checkout en serie | **Cerrada**; run [46146016505](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46146016505), checkout con 2 VUs, **29,55 compras/s**, 7 098 eventos consumidos, 0 reintentos/DLQ/fallos |
> | H5-F1 | PR #198 abierto; P1 #182–#191 abiertos | **Cerrada**; PR frontend [#198](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/pull/198) mergeado (`cad0d6e`), frontend [#145](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/issues/145) y los P1 #182/#184/#186/#188/#189/#190 cerrados; los P2 #209/#210/#211 se cerraron después con #212/#213/#216 |
> | H5-X1 / producción | Verificado el 2026-11-27 | **Parcial**: catálogo **503** por G6; guardia de gateway activa (directo **403** `GATEWAY_REQUIRED`, #283/#308 cerrados); E2E real 1/3. Ver [`estado-produccion.md`](operacion/estado-produccion.md) |
> | Runs de referencia | `46050322098` / `46048924659` | backend [46337363514](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46337363514), frontend [46329392449](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/actions/runs/46329392449), specs [46337733027](https://github.com/Taller-SW-Web/G3-Chatbot-specs/actions/runs/46337733027) |
>
> Fuente vigente: esta tabla, [`estado-produccion.md`](operacion/estado-produccion.md) y [`evidencia-hito-6.md`](evidencia-hito-6.md). Las secciones 4.1, 5, 7 y 8 muestran el estado vigente y conservan el corte anterior en bloques históricos.

Este documento reúne la evidencia verificable del Hito 5. No repite los casos: la matriz operativa está en [`casos-prueba-hito-5.md`](casos-prueba-hito-5.md). Cuando una sección aún no tiene evidencia, se indica el issue que la va a producir; no se marca como cumplida.

## 1. Resumen

| Entregable | Estado | Evidencia |
|---|---|---|
| CI/CD y seguridad | ✅ | Backend #210 (DAST), #212/#214/#215 (CI); frontend #152; specs #220; runs de `development` |
| Pruebas de integración y E2E | ✅ | Backend y frontend CI; `tests/integration`, `tests/e2e` |
| Pruebas de contrato G7/G6/G2/G5 | ✅ | `tests/contract/`, job bloqueante `contract`; backend #226–#229, run 46050322098 |
| Evals del chatbot | ✅ | **9/9, 0 skipped** con `gpt-6-luna`, [run 46166152507](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46166152507); #175 y #258 cerradas. La corrida 7/9 de `46073219673` es histórica |
| Performance | ✅ | [`slo-performance.md`](slo-performance.md); run [46146016505](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46146016505) con checkout paralelo (2 VUs), 29,55 compras/s, 7 098 eventos |
| Lighthouse y accesibilidad | ✅ | Frontend #180, job `lighthouse`, run 46048924659 |
| API Management | ✅ | ADR-0031; backend #211/#214 y frontend #152; Kong desplegado en Railway (backend #178/#179, frontend #142 cerrados), verificado el 2026-11-27 |
| Mecanismo asíncrono | ✅ | [`evidencia-mecanismo-asincrono.md`](evidencia-mecanismo-asincrono.md); #215 mergeado |
| Casos de prueba y DoD | ✅ | [`casos-prueba-hito-5.md`](casos-prueba-hito-5.md) |
| Evaluación integral del frontend (H5-F1) | ✅ | [Informe](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/development/docs/evaluacion-integral-frontend.md); PR #198 mergeado (`cad0d6e`); #145 y P1 #182/#184/#186/#188/#189/#190 cerrados; P2 #209/#210/#211 cerrados con #212/#213/#216; ver §4.1 |
| Producción | 🟡 | `/health` 200; Kong 3.9.5; **catálogo 503 por G6**; guardia de gateway activa (directo 403); H5-X1 **parcial**. Ver [`estado-produccion.md`](operacion/estado-produccion.md) |

## 2. CI/CD y seguridad

| Evidencia | Enlace |
|---|---|
| Backend `development`: lint, tipos, unitarias, contrato, integración, OpenAPI, módulos, DAST, Trivy, Sonar y gate `test` | [run 46050322098](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46050322098) · `11a25be` |
| Frontend `development`: lint/typecheck, unitarias, Lighthouse, E2E, build, módulos, Sonar y Vercel | [run 46048924659](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/actions/runs/46048924659) · `a99886e` |
| Specs `development`: OpenSpec y enlaces | [run 45936461820](https://github.com/Taller-SW-Web/G3-Chatbot-specs/actions/runs/45936461820) · `c4340c5` |
| DAST con OWASP ZAP y gate de alertas High | Backend #210, job `DAST (OWASP ZAP)` |
| Ruleset y CODEOWNERS en backend/frontend | H5-C4, ADR-0024; `.github/CODEOWNERS` |

La protección de rama de backend y frontend exige el check `test`/`check`, 1 aprobación y code owner review; specs #220 restringe los PRs a Mathias y David.

## 3. Integración backend

| Suite | Archivos representativos | Resultado |
|---|---|---|
| PostgreSQL real | `tests/integration/mod_catalog/`, `tests/integration/mod_chat/`, `tests/integration/mod_checkout/`, `tests/integration/mod_orders/` | Job `Migrations and integration tests` en verde |
| RabbitMQ | `tests/integration/test_outbox_consumer_rabbitmq.py`, `test_rabbitmq_outbox_publisher.py` | Job de integración en verde; cubre publicación, consumo, reintentos y reconexión |
| Kong | `tests/integration/test_gateway_kong.py` | Job `Gateway integration (Kong OSS)` en verde; cubre `/health`, `/api/v1`, SSE, adjuntos, 1 MB/6 MB, OpenAPI y rate limit |

## 4. E2E frontend

| Suite | Qué cubre | Evidencia |
|---|---|---|
| `tests/e2e/smoke.spec.ts` | Flujo principal: catálogo, carrito, checkout, pedido y postventa | [run 45925602758](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/actions/runs/45925602758), job `E2E` |
| `tests/e2e/chat.real.spec.ts` | Chat, SSE e historial | [run 45925602758](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/actions/runs/45925602758), job `E2E` |
| `tests/e2e/home.spec.ts` | Home, ofertas y navegación | [run 45925602758](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/actions/runs/45925602758), job `E2E` |
| `tests/e2e/gateway.spec.ts` | Mismo origen y cabeceras del gateway cuando `PLAYWRIGHT_VERIFY_GATEWAY=true` | [run 45925602758](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/actions/runs/45925602758), job `E2E`; verificación manual contra Vercel en #142 |
| `tests/e2e/mobile-first.spec.ts` | Viewports móviles y zonas táctiles | [run 45925602758](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/actions/runs/45925602758), job `E2E` |

Los E2E corren con los módulos externos en `fake` (ADR-0022) y sin LLM real; los recorridos contra el entorno real están en `chat.real.spec.ts` y en la verificación manual de #142/#183.

### 4.1 Evaluación integral del frontend (H5-F1)

**Estado vigente (2026-11-30): cerrada.** El informe [`evaluacion-integral-frontend.md`](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/development/docs/evaluacion-integral-frontend.md) consolidó la revisión 8/8 módulos en el PR frontend [#198](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/pull/198), mergeado en `development` el 2026-11-28 (`cad0d6e`). La issue frontend [#145](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/issues/145) quedó cerrada y los P1 se corrigieron con los PRs [#199](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/pull/199) (auth), [#200](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/pull/200) (carrito), [#201](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/pull/201) (checkout), [#202](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/pull/202) (postventa), [#193](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/pull/193) (chat) y [#194](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/pull/194) (modales). Los P2 de la misma pasada (#183, #185, #187 y #191) cerraron con #197/#207, #195, #204 y #206; los P2 del bot #209/#210/#211 cerraron con #212/#213/#216. Evidencia de CI: [run 46329392449](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/actions/runs/46329392449) (`6109b47`).

> **Histórico 2026-11-27.** Al corte, el informe consolidaba la revisión 8/8 en el PR frontend [#198](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/pull/198) (pendiente de merge) y los hallazgos estaban distribuidos por módulo en frontend #182–#191; los P1 abiertos eran #182 (auth), #184 (carrito), #186 (checkout), #188 (postventa), #189 (chat) y #190 (modales compartidos). H5-F1 quedaba 🟡 hasta corregir esos P1.

## 5. Performance

**Estado vigente (2026-11-28): cerrada.** La corrida [46146016505](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46146016505) (`dd07137`) mide el checkout en paralelo con **2 VUs** y **29,55 compras/s**, con **7 098 eventos consumidos**, 0 reintentos, 0 DLQ y 0 fallos. Los tres flujos cumplen los SLO con 100 % de checks y 0 % de errores; p95 máximo del checkout: 31 ms (pago). backend [#190](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/190) está cerrada y los detalles quedan en [`slo-performance.md`](slo-performance.md).

> **Histórico 2026-11-26 (H5-P5).** La corrida [45887721116](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/45887721116) consumió **1 533 eventos** con 0 reintentos/DLQ/fallos y midió el checkout **en serie** a **12,77 compras/s**. Se conserva como línea base; el escenario de un solo cliente ya no es el vigente.

Lighthouse CI (H5-P4) corre en el gate `check` con el preset móvil y presupuestos bloqueantes de LCP, CLS, peso JS/total y accesibilidad, más TBT como proxy de INP. La excepción de CI 4800/350 está aprobada y documentada en [`rendimiento-lighthouse.md`](../../G3-Chatbot-frontend/docs/rendimiento-lighthouse.md). Evidencia: frontend #180, [run 46048924659](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/actions/runs/46048924659), job `Lighthouse CI`; el reporte se publica como artefacto `lighthouse-reports`.

## 6. Mecanismo asíncrono

La evidencia completa está en [`evidencia-mecanismo-asincrono.md`](evidencia-mecanismo-asincrono.md):

- Diagrama outbox → RabbitMQ → consumidor.
- Pago `PED-2026-00094` publicado y consumido en procesos separados; `message_id` coincide con la fila del outbox.
- Prueba con el broker caído: el outbox retiene y publica al volver, sin perder eventos.
- Corrección de reconexión del consumidor en backend #215, mergeada y desplegada; logs de `consumer_started` y `event=consumed`.

## 7. Contratos y evals

Contratos G7/G6/G2/G5: cerrados con backend #226–#229. `tests/contract/` fija los OpenAPI publicados con hash en `contracts.lock.json`, los clientes se prueban con `respx` y el job `contract` es bloqueante dentro de `test`; el drift semanal vive en `contract-drift.yml`. Evidencia: [run 46050322098](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46050322098), job `Contract tests`.

Evals: **estado vigente (2026-11-28), cerrada.** La suite y el workflow están en `development` (backend #230): 9 casos, reporte `evals-report.json`. La corrida [46166152507](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46166152507) aprobó **9/9, 0 skipped** con `gpt-6-luna` y `LLM_TEMPERATURE=0`; backend [#175](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/175) y [#258](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/258) quedaron cerradas. `LLM_API_KEY` está configurada en el environment `evals` (backend #245).

> **Histórico 2026-11-27.** La primera corrida real fue [46073219673](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46073219673) (commit `11a25be`) con `gpt-6-luna`: **7/9 aprobados**. Ninguna respuesta inventó precios, stock ni datos.
>
> | Corrida histórica | Modelo | Resultado |
> |---|---|---|
> | [run 46073219673](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46073219673) (commit `11a25be`) | `gpt-6-luna` (el de producción) | 7/9 aprobados |
> | run 46072770923 | `gpt-4o-mini` (default del workflow) | Descartada: todas las llamadas al LLM fallaron y el chat cayó en modo degradado |
>
> Los 2 fallos de esa corrida, documentados caso por caso en backend [#175](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/175), eran de elección de herramienta, no de datos inventados:
>
> 1. `test_search_reference_conversation`: el modelo eligió `recomendar_productos` (con `talla: 42`) en vez de `buscar_productos`.
> 2. `test_prices_are_only_quoted_from_tool_data`: buscó el producto pero no llamó a `ver_detalle_producto`; no citó ningún precio.
>
> Ambos casos pasan en la corrida vigente; el default incompatible del workflow y los casos degradados que pasaban como aprobados se corrigieron al cerrar [#258](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/258).

## 8. Producción

**Estado vigente (snapshot 2026-11-30 02:00 UTC; fuente: [`estado-produccion.md`](operacion/estado-produccion.md)).**

| Verificación | Resultado vigente |
|---|---|
| `GET https://g3-chatbot-frontend.vercel.app/` | `200` |
| `GET https://g3-chatbot-backend.up.railway.app/health` | `200` `{"status":"ok","emailMode":"fake"}` |
| `/health/ready`, `/openapi.json` y `/api/v1/*` directos al backend | `403` `GATEWAY_REQUIRED`; guardia de gateway activa (#283/#308 cerrados) |
| `/api/v1/sesion/perfil` por Kong / Vercel | `401` sin sesión; el gateway inyecta `X-Gateway-Secret` y `x-gateway: kong` |
| Kong | `3.9.5`, `/health` 200 con `Via: 1.1 kong/3.9.5`; `/openapi.json` 200 con 49 paths |
| Catálogo | `503 SERVICIO_NO_DISPONIBLE` + `correlationId`: **G6** no resuelve (APIM `NXDOMAIN`; Container App detenida). Issue de monitoreo: backend [#306](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/306) |
| `Verify production` (`7fee422`) | ✅ [run 46337363514](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46337363514): liveness/OpenAPI/readiness/frontend `ok`, guardia `ok`, catálogo `warn` (503) |
| E2E real | **1/3**; el bloqueo es catálogo/G6 (`estado-produccion.md` §3) |
| Adjuntos | `ATTACHMENT_STORAGE` en `supabase`/`local`: revisar volumen y bucket antes de la demo |

> **Histórico 2026-11-27.** Verificación de ese día, conservada como evidencia del corte:
>
> | Verificación | Resultado al 2026-11-27 |
> |---|---|
> | `GET https://g3-chatbot-backend.up.railway.app/health` | `200` |
> | Backend y consumer en Railway | Ambos `Online`; consumer sin dominio público |
> | Gateway Kong | Servicio `G3-Chatbot-gateway` en Railway (`g3-chatbot-gateway-production.up.railway.app`), deploy `SUCCESS`; `/health` 200 con `via: 1.1 kong/3.9.5`; `/api/v1/catalogo/productos` 200 con rate limit 120/min; ruta no declarada 404; `/openapi.json` y `/docs` 200 por Kong con 60/min; el proxy del frontend en Vercel respondía con `via: kong` y `x-kong-request-id` |
> | Adjuntos | `ATTACHMENT_STORAGE=local` sobre volumen; el cierre operativo y el checklist están en el [runbook §13](operacion/adjuntos-supabase.md#13-estado-de-cierre-2026-11-27); specs #53 quedó como tracking documental cerrado |

## 9. Limitaciones conocidas

- **H5-C3** (deploy de producción por Actions): abandonada por decisión del owner (Ankarmin, 2026-11-27); quedó sin implementar: frontend #139 se cerró como `NOT_PLANNED` al moverse a specs y specs #50 está cerrada. Hoy producción se despliega desde `development` por Vercel y Railway.
- **Evals**: cerradas con **9/9, 0 skipped** en `gpt-6-luna` ([run 46166152507](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46166152507)); backend #175 y #258 cerradas. La corrida 7/9 de `46073219673` y el default `gpt-4o-mini` quedan como histórico.
- **Lighthouse** ya está en el gate `check` (H5-P4 cerrado, frontend #180); la deuda de LCP/TBT en CI sigue en frontend #164.
- **Adjuntos** en producción usan `supabase`/`local`; revisar volumen y bucket antes de la demo. El cierre operativo y el checklist están en el [runbook §13](operacion/adjuntos-supabase.md#13-estado-de-cierre-2026-11-27).
- **SMTP** no está configurado en producción; los correos usan `FakeEmailSender`.
- **Módulos externos** se simulan con `fake` en CI y en la demo; las pruebas reales con G5/G6/G7 se registran aparte.
- **Producción (H5-X1)**: catálogo en 503 por G6 y E2E real 1/3; el gateway ya exige `X-Gateway-Secret` en acceso directo. Ver [`estado-produccion.md`](operacion/estado-produccion.md).

## 10. Cómo reproducir

```bash
# Backend
pytest tests/unit -q
pytest tests/integration -q
python scripts/check_modules.py
python scripts/export_openapi.py --check

# Frontend
pnpm test
pnpm test:e2e
pnpm modules:check
pnpm build

# Specs
python scripts/check_links.py
npx --yes @fission-ai/openspec validate --specs
```

Las corridas de CI enlazadas en §2 son la referencia para el Hito 5; las locales sirven para reproducir un caso concreto.
