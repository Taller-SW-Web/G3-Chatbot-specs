# Estado de producción — Canal Chatbot G3

> **Snapshot:** 2026-11-30 02:00 UTC; frontend UI/UX re-verificado a las 03:30 UTC tras el deploy `d979c6f`. No es un monitoreo continuo; re-verificar antes de la demo.
> **Commits:** backend `7fee422`, frontend `d979c6f`; specs `74f62cb`.
> **Regla:** este documento declara el estado real, incluido lo que está degradado. No reemplaza los runbooks.

## 1. Checks de solo lectura

| Check | Resultado | Lectura |
|---|---|---|
| `GET https://g3-chatbot-frontend.vercel.app/` | **200** | Frontend vivo |
| `GET https://g3-chatbot-backend.up.railway.app/health` | **200** `{"status":"ok","emailMode":"fake"}` | Liveness; correo simulado |
| `GET .../health/ready` directo | **403** `GATEWAY_REQUIRED` | Guardia activa; se consulta por Kong |
| `GET .../health/dependencies` | **200** `{"status":"degraded"}` | G7/G5 `up`; G6 `unreachable`; G5-M2 `timeout` |
| `GET .../metrics` | **200** `text/plain; version=0.0.4` | Métricas RED en proceso; sin scrape/dashboard |
| `GET .../openapi.json` directo | **403** `GATEWAY_REQUIRED` | Guardia activa (#283) |
| `GET .../openapi.json` por Kong | **200**, 49 paths | Contrato servido por el gateway |
| Kong `https://g3-chatbot-gateway-production.up.railway.app/health` | **200**, `Via: 1.1 kong/3.9.5` | Gateway vivo |
| `GET .../api/v1/sesion/perfil` directo | **403** `GATEWAY_REQUIRED` | Guardia activa (#283 cerrado) |
| `GET .../api/v1/chat/conversaciones` directo | **403** `GATEWAY_REQUIRED` | Sin bypass directo |
| `GET .../api/v1/sesion/perfil` por Kong / Vercel | **401** | Auth funciona; el header se inyecta |
| `GET .../api/v1/catalogo/productos` | **503** `SERVICIO_NO_DISPONIBLE` + `correlationId` | G6 no disponible |
| `GET .../api/v1/catalogo/promociones` | **503** `SERVICIO_NO_DISPONIBLE` | G6 no disponible |
| G6 host `apim-g6-productos-chile.azure-api.net` | **NXDOMAIN** | El APIM configurado no resuelve |
| G6 host `api-gateway.calmgrass-...` | HTML “Azure Container App - Unavailable” (`404`) | Container App detenido |
| `Verify production` (`7fee422`) | ✅ run `46337363514` | Liveness/OpenAPI/readiness/frontend `ok`; guardia `ok` (403); catálogo `warn` (503); run verde |
| `Catalog warm-up` | ✅ run `46337394026` | Modo monitor; no falla por G6 |
| Alerta de monitoreo | ✅ issue [#306](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/306) | Abierta por catálogo 503; se cierra al recuperarse |

## 2. Estado por componente

| Componente | Estado | Nota |
|---|---|---|
| Frontend Vercel | ✅ 200 | Producción desde `development` en `d979c6f`, que incluye los fixes de accesibilidad de #223 (contraste del error y del placeholder, `role="group"` del feedback y `reduced motion`); proxy a Kong verificado (`x-gateway: kong`). Evidencia AA en [`ux/evidencia-ui-ux.md`](../ux/evidencia-ui-ux.md) |
| Backend Railway | ✅ health 200; directo 403 | Deployment `7fee422` en `SUCCESS`; `emailMode=fake` |
| Kong | ✅ 3.9.5 | Rate limit, OpenAPI y `X-Gateway-Secret` inyectado |
| PostgreSQL/Supabase | ✅ ready | `database: up` |
| G7 Seguridad | ✅ real | Auth/JWT/MFA; no re-ejecutado con sesión real |
| G5 Ventas/Postventa | ✅ certificado | Cold start posible; acta G5 |
| G6 Productos | ❌ DNS/Container App | APIM `NXDOMAIN`; host directo 404 “Unavailable” |
| G2 Despacho | 🟡 contrato | No verificado en vivo |
| RabbitMQ/consumidor | 🟡 evidencia 2026-11-27 | No re-verificado al HEAD |
| SMTP | ❌ `fake` | No envía correo real |
| Adjuntos | 🟡 `supabase`/`local` | Revisar volumen y bucket en la demo |
| Observabilidad | 🟡 parcial | `/metrics`, `/health/dependencies`, verificación post-despliegue y alerta por issue; sin dashboard, trazas ni RUM |
| CI/CD | ✅ | Backend y consumer `7fee422` en `SUCCESS`; `Verify production` verde con `catalog=warn`; monitoreo separado del gate (#298) |

## 3. Incidente activo: catálogo/G6

- El host configurado `apim-g6-productos-chile.azure-api.net` **no resuelve** (NXDOMAIN) y el host directo `api-gateway.calmgrass-...` responde 404 “Azure Container App - Unavailable”.
- G3 usa `PRODUCTS_BASE_URL=https://apim-g6-productos-chile.azure-api.net/api/v1` y `PRODUCTS_AUTH_MODE=service` (token M2M de G7 con `aud=api-productos`, `scope=catalogo:leer`).
- El BFF responde 503 `SERVICIO_NO_DISPONIBLE` para colecciones; ya no propaga 404 (#294).
- **Impacto:** home, catálogo, búsqueda, carrito y checkout con datos reales; E2E real 1/3.
- **Acción:** H6-00/H6-01: G6 debe restaurar el APIM/DNS o entregar la URL vigente. Coordinación en [G6 #27](https://github.com/Taller-SW-Web/G6-Productos-Ofertas-backend/issues/27#issuecomment-7266527750). Mientras tanto, fallback declarado.
- **Efecto en CI/CD:** `7fee422` desplegó backend y consumer en `SUCCESS` el 2026-11-30 01:45 UTC. La verificación post-despliegue [46337363514](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46337363514) quedó verde con `openapi=49 paths`, `gateway_guard=ok (403)` y `catalog=warn`; el warm-up [46337394026](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46337394026) corre en modo monitor. Un G6 caído ya no bloquea un deployment (#298).
- **Alerta activa:** issue [#306](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/306) (`monitoreo-produccion`), abierta por el catálogo 503; se cerrará cuando el smoke vuelva a `ok`.

## 4. Límites y riesgos

- **#283 y #308:** cerrados. Backend directo en 403 `GATEWAY_REQUIRED`; `/openapi.json` se lee por Kong. El secreto no se expuso.
- **#284, #286, #287, #288, #289:** corregidos y desplegados (doble barrera de devoluciones, idempotencia por cliente, cookies en refresh inválido, correo enmascarado y límite de uploads).
- **G6:** bloqueo externo (DNS/Container App); el catálogo seguirá en 503 hasta que G6 lo restaure.
- **SMTP/Storage:** excepciones aceptadas con riesgo; declararlas en la demo.
- **Observabilidad:** `/health` no detecta el catálogo caído; ahora lo hacen `/health/dependencies`, `/metrics` y la issue `monitoreo-produccion`. Sin dashboard ni trazas.
- **Monitoreo vs gate:** `source.checkSuites=true` en backend y consumer sigue esperando todos los check suites. Los workflows de monitoreo ya no fallan sobre el commit, pero el owner debe decidir si desactiva `checkSuites` o mueve el deploy a GitHub Actions (#298).
- **Datos:** no usar datos reales en la demo; el correo es fake.

## 5. Cómo re-verificar

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://g3-chatbot-frontend.vercel.app/
curl -s https://g3-chatbot-backend.up.railway.app/health
curl -s https://g3-chatbot-gateway-production.up.railway.app/health/ready
curl -s https://g3-chatbot-backend.up.railway.app/health/dependencies
curl -s https://g3-chatbot-backend.up.railway.app/metrics | Select-Object -First 5
curl -s https://g3-chatbot-gateway-production.up.railway.app/openapi.json | Select-Object -First 1
curl -s "https://g3-chatbot-backend.up.railway.app/api/v1/catalogo/productos?pagina=1&tamanio=10"
curl -sI https://g3-chatbot-gateway-production.up.railway.app/health
curl -s -o /dev/null -w "%{http_code}\n" https://g3-chatbot-backend.up.railway.app/api/v1/sesion/perfil
```

El último comando debe devolver **403**; el mismo path por Kong o por Vercel debe devolver **401**.

## 6. Enlaces

[`operacion/observabilidad-alertas.md`](observabilidad-alertas.md), [`operacion/despliegues-railway.md`](despliegues-railway.md), [`evidencia-hito-6.md`](../evidencia-hito-6.md), [`ux/evidencia-ui-ux.md`](../ux/evidencia-ui-ux.md), [`seguridad/informe-pruebas-seguridad.md`](../seguridad/informe-pruebas-seguridad.md).
