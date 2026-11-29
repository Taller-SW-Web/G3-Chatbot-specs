# Evidencia del Hito 5

> Tarea **H5-I3** de [`odd/tasks/hito-5.md`](../odd/tasks/hito-5.md), issue [#61](https://github.com/Taller-SW-Web/G3-Chatbot-specs/issues/61).
> Fecha de corte: **2026-11-27** (UTC). Entorno de referencia: `development` en backend, frontend y specs; producción sobre `development`.

> [!IMPORTANT] Actualización 2026-11-29
> El cuerpo de este documento conserva el corte del **2026-11-27** como evidencia histórica. Al HEAD `ef195cb`/`0c24277`, estos datos cambiaron:
>
> | Tema | Estado al 2026-11-27 | Estado verificado al 2026-11-29 |
> |---|---|---|
> | Evals | 7/9; #175/#258 abiertos | **9/9, 0 skipped**; run [46166152507](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46166152507); #175/#258 cerrados |
> | H5-P3 | Pendiente; checkout en serie | **Cerrada**; run [46146016505](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46146016505), checkout 2 VUs, 29,55 compras/s |
> | H5-F1 | PR #198 abierto; P1 #182–#191 abiertos | **Cerrada**; PR #198 mergeado; P1 cerrados; quedan P2 #209–#211 |
> | H5-X1 | Producción verificada | **Parcial**: catálogo 404/503 por G6; gateway bypass #283; E2E real 1/3 |
> | Runs de referencia | `46050322098`/`46048924659` | `46191208312`/`46139308487`/`46166152507`/`46146016505` |
>
> Para el estado vigente usar esta tabla y [`estado-produccion.md`](operacion/estado-produccion.md). No presentar las secciones de abajo sin esta corrección.

Este documento reúne la evidencia verificable del Hito 5. No repite los casos: la matriz operativa está en [`casos-prueba-hito-5.md`](casos-prueba-hito-5.md). Cuando una sección aún no tiene evidencia, se indica el issue que la va a producir; no se marca como cumplida.

> [!IMPORTANT] Actualización 2026-11-29
> El cuerpo de este documento conserva el corte del 2026-11-27. Al HEAD actual:
> - **Evals:** **9/9, 0 skipped** con `gpt-6-luna`, run [46166152507](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46166152507); #175 y #258 cerradas.
> - **H5-P3:** cerrada; run [46146016505](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46146016505) con checkout paralelo (2 VUs), **29,55 compras/s**, 7 098 eventos consumidos, 0 fallos.
> - **H5-F1:** cerrada; PR frontend [#198](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/pull/198) mergeado (`cad0d6e`), #145 y los P1 #182/#184/#186/#188/#189/#190 cerrados. Quedan P2 #209/#210/#211.
> - **H5-X1:** **parcial**; el 2026-11-29 el catálogo devuelve 404/503 por G6 y el gateway directo no exige `X-Gateway-Secret` (#283). `/health` y `/health/ready` siguen 200.
> - **Runs vigentes:** backend [46191208312](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46191208312), frontend [46139308487](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/actions/runs/46139308487), specs [46134781778](https://github.com/Taller-SW-Web/G3-Chatbot-specs/actions/runs/46134781778).
> - **E2E real:** [46170508677](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/actions/runs/46170508677) → 1/3; **catálogo/G6** es el bloqueo.
>
> Para el estado vigente, usar esta actualización y [`evidencia-hito-6.md`](evidencia-hito-6.md). Las secciones 4.1, 5, 7 y 8 conservan el estado histórico del 27/11.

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
| Evaluación integral del frontend (H5-F1) | ✅ | [Informe](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/development/docs/evaluacion-integral-frontend.md); PR #198 mergeado (`cad0d6e`); #145 y P1 #182/#184/#186/#188/#189/#190 cerrados; quedan P2 #209/#210/#211; ver §4.1 |
| Producción | 🟡 | `/health` y `/health/ready` 200; Kong 3.9.5; **catálogo 404/503 por G6**; gateway bypass #283; H5-X1 **parcial**, no vigente al HEAD. Ver [`estado-produccion.md`](operacion/estado-produccion.md) |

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

El informe [`evaluacion-integral-frontend.md`](../../G3-Chatbot-frontend/docs/evaluacion-integral-frontend.md) consolida la revisión 8/8 módulos en el PR frontend [#198](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/pull/198) (pendiente de merge al corte). Los hallazgos están distribuidos por módulo en frontend #182–#191; los P1 abiertos son #182 (auth), #184 (carrito), #186 (checkout), #188 (postventa), #189 (chat) y #190 (modales compartidos). H5-F1 queda 🟡 hasta corregir esos P1; no se presenta como cierre.

## 5. Performance

| Evidencia | Enlace |
|---|---|
| SLO y resultados de k6 | [`slo-performance.md`](slo-performance.md) |
| Corrida con RabbitMQ y consumidor (H5-P5) | [run 45887721116](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/45887721116) |
| Resultado | 1533 eventos consumidos, 0 reintentos/DLQ/fallos; checkout 12,77 compras/s |

La medición del checkout en paralelo con más clientes del fake de Seguridad (H5-P3) sigue abierta en [backend #190](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/190), asignada a Lume03; la corrida registrada mide el checkout en serie.

Lighthouse CI (H5-P4) corre en el gate `check` con el preset móvil y presupuestos bloqueantes de LCP, CLS, peso JS/total y accesibilidad, más TBT como proxy de INP. La excepción de CI 4800/350 está aprobada y documentada en [`rendimiento-lighthouse.md`](../../G3-Chatbot-frontend/docs/rendimiento-lighthouse.md). Evidencia: frontend #180, [run 46048924659](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/actions/runs/46048924659), job `Lighthouse CI`; el reporte se publica como artefacto `lighthouse-reports`.

## 6. Mecanismo asíncrono

La evidencia completa está en [`evidencia-mecanismo-asincrono.md`](evidencia-mecanismo-asincrono.md):

- Diagrama outbox → RabbitMQ → consumidor.
- Pago `PED-2026-00094` publicado y consumido en procesos separados; `message_id` coincide con la fila del outbox.
- Prueba con el broker caído: el outbox retiene y publica al volver, sin perder eventos.
- Corrección de reconexión del consumidor en backend #215, mergeada y desplegada; logs de `consumer_started` y `event=consumed`.

## 7. Contratos y evals

Contratos G7/G6/G2/G5: cerrados con backend #226–#229. `tests/contract/` fija los OpenAPI publicados con hash en `contracts.lock.json`, los clientes se prueban con `respx` y el job `contract` es bloqueante dentro de `test`; el drift semanal vive en `contract-drift.yml`. Evidencia: [run 46050322098](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46050322098), job `Contract tests`.

Evals: la suite y el workflow están en `development` (backend #230): 9 casos, reporte `evals-report.json`, corrida manual o nocturna. `LLM_API_KEY` está configurada en el environment `evals` (backend #245).

| Corrida | Modelo | Resultado |
|---|---|---|
| [run 46073219673](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46073219673) (commit `11a25be`) | `gpt-6-luna` (el de producción) | 7/9 aprobados. Ninguna respuesta inventa precios, stock ni datos |
| run 46072770923 | `gpt-4o-mini` (default del workflow) | Descartada: todas las llamadas al LLM fallaron y el chat cayó en modo degradado |

Fallos de la corrida válida, documentados caso por caso en [backend #175](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/175):

1. `test_search_reference_conversation`: el modelo eligió `recomendar_productos` (con `talla: 42`) en vez de `buscar_productos`.
2. `test_prices_are_only_quoted_from_tool_data`: buscó el producto pero no llamó a `ver_detalle_producto`; no citó ningún precio.

Ambos son de elección de herramienta, no de datos inventados. El default incompatible del workflow y los casos degradados que pasan como aprobados se siguen en [backend #258](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/258).

## 8. Producción

| Verificación | Resultado |
|---|---|
| `GET https://g3-chatbot-backend.up.railway.app/health` | `200` |
| Backend y consumer en Railway | Ambos `Online`; consumer sin dominio público |
| Gateway Kong | Servicio `G3-Chatbot-gateway` en Railway (`g3-chatbot-gateway-production.up.railway.app`), deploy `SUCCESS`. Verificado el 2026-11-27: `/health` 200 con `via: 1.1 kong/3.9.5`; `/api/v1/catalogo/productos` 200 con rate limit 120/min; ruta no declarada 404; `/openapi.json` y `/docs` 200 por Kong con 60/min; el proxy del frontend en Vercel responde con `via: kong` y `x-kong-request-id` |
| Adjuntos | `ATTACHMENT_STORAGE=local` sobre volumen; el cierre operativo y el checklist están en el [runbook §13](operacion/adjuntos-supabase.md#13-estado-de-cierre-2026-11-27); specs #53 quedó como tracking documental cerrado |

## 9. Limitaciones conocidas

- **H5-C3** (deploy de producción por Actions): abandonada por decisión del owner (Ankarmin, 2026-11-27); quedó sin implementar: frontend #139 se cerró como `NOT_PLANNED` al moverse a specs y specs #50 está cerrada. Hoy producción se despliega desde `development` por Vercel y Railway.
- **Evals**: la corrida real da 7/9; los 2 fallos son de elección de herramienta y quedan en seguimiento (backend #175 y #258). El workflow debe correr con `llm_model=gpt-6-luna` hasta cerrar backend #258.
- **Lighthouse** ya está en el gate `check` (H5-P4 cerrado, frontend #180); la deuda de LCP/TBT en CI sigue en frontend #164.
- **Adjuntos** en producción usan almacenamiento local y volumen efímero; el cierre operativo y el checklist están en el [runbook §13](operacion/adjuntos-supabase.md#13-estado-de-cierre-2026-11-27).
- **SMTP** no está configurado en producción; los correos usan `FakeEmailSender`.
- **Módulos externos** se simulan con `fake` en CI y en la demo; las pruebas reales con G5/G6/G7 se registran aparte.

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
