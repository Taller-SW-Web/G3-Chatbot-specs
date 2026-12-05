# Estado de producción — Canal Chatbot G3

> **Snapshot:** 2026-12-05 06:30 UTC. No es un monitoreo continuo; re-verificar antes de la demo.
> **Commits:** backend `e73ba39`, frontend `d979c6f`; specs `9d97d2d`.
> **Regla:** este documento declara el estado real, incluido lo que está degradado. No reemplaza los runbooks.

## 1. Checks de solo lectura

| Check | Resultado | Lectura |
|---|---|---|
| `GET https://g3-chatbot-frontend.vercel.app/` | **200** | Frontend vivo |
| `GET https://g3-chatbot-backend.up.railway.app/health` | **200** `{"status":"ok","emailMode":"fake"}` | Liveness; correo simulado |
| `GET .../health/ready` directo | **403** `GATEWAY_REQUIRED` | Guardia activa; se consulta por Kong |
| `GET .../health/ready` por Kong | **200** `{"status":"ok","database":"up"}` | DB responde |
| `GET .../health/dependencies` por Kong | **200** `{"status":"degraded"}` | G7 `up`; G6 `up` (200); G5 `up`; G5-M2 `timeout` por cold start |
| `GET .../metrics` | **403** directo; **404** por Kong | Endpoint interno: se consulta con `X-Gateway-Secret` desde un scraper confiable |
| `GET .../openapi.json` directo | **403** `GATEWAY_REQUIRED` | Guardia activa (#283) |
| `GET .../openapi.json` por Kong | **200**, 49 paths | Contrato servido por el gateway |
| Kong `https://g3-chatbot-gateway-production.up.railway.app/health` | **200**, `Via: 1.1 kong/3.9.5` | Gateway vivo |
| `GET .../api/v1/sesion/perfil` directo | **403** `GATEWAY_REQUIRED` | Guardia activa (#283 cerrado) |
| `GET .../api/v1/chat/conversaciones` directo | **403** `GATEWAY_REQUIRED` | Sin bypass directo |
| `GET .../api/v1/sesion/perfil` por Kong / Vercel | **401** | Auth funciona; el header se inyecta |
| `GET .../api/v1/catalogo/productos` | **200** con productos | G6 operativo; el catálogo vuelve a datos reales |
| `GET .../api/v1/catalogo/promociones` | **200** con promociones | G6 operativo |
| G6 host `apim-g6-productos-chile.azure-api.net` | **NXDOMAIN** | El APIM configurado no resuelve; el backend usa una URL operativa |
| `Verify production` (`e73ba39`) | ✅ run `47488698490` | Liveness/OpenAPI/readiness/guardia/frontend/catálogo en verde |
| `Catalog warm-up` | ✅ modo monitor | No falla por G6 |
| Alerta de monitoreo | ✅ issue [#306](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/306) cerrada | Abierta el 2026-11-29 y cerrada al volver G6 |

## 2. Estado por componente

| Componente | Estado | Nota |
|---|---|---|
| Frontend Vercel | ✅ 200 | `d979c6f`, con los fixes AA de #223; proxy a Kong verificado (`x-gateway: kong`) |
| Backend Railway | ✅ health 200; directo 403 | Deploy `e73ba39` en `SUCCESS`; `emailMode=fake` |
| Kong | ✅ 3.9.5 | Rate limit, OpenAPI y `X-Gateway-Secret` inyectado |
| PostgreSQL/Supabase | ✅ ready | `database: up` |
| G7 Seguridad | ✅ real | Auth/JWT/MFA; código APIM mergeado (#314), clave de suscripción pendiente en Railway (#313) |
| G5 Ventas/Postventa | ✅ certificado | Cold start en Postventa (timeout de 1,5 s en el probe); precalentar antes de la demo |
| G6 Productos | ✅ operativo | Catálogo y promociones 200; el APIM configurado sigue en NXDOMAIN y hay que mantener la URL operativa |
| G2 Despacho | 🟡 contrato | No verificado en vivo |
| RabbitMQ/consumidor | 🟡 evidencia 2026-11-27 | Re-verificar al HEAD antes de la demo |
| SMTP | ❌ `fake` | No envía correo real; excepción declarada |
| Adjuntos | ✅ `supabase` | Bucket y variables configurados; verificar en la demo |
| Observabilidad | 🟡 parcial | `/health/dependencies`, alerta por issue y `/metrics` interno; sin dashboard, trazas ni RUM |
| CI/CD | ✅ | Backend y consumer `e73ba39`; `Verify production` verde; monitoreo separado del gate (#298); cero PRs abiertos |

## 3. Incidente G6: resuelto

- El 2026-11-29 G6 dejó de responder: `apim-g6-productos-chile.azure-api.net` quedó en NXDOMAIN y el Container App directo devolvía 404 “Unavailable”.
- El 2026-12-05 G6 volvió a responder. El catálogo y las promociones por el gateway devuelven **200 con datos**; `/health/dependencies` reporta `products: up` (HTTP 200).
- La alerta [#306](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/306) se cerró al recuperarse; el warm-up y el smoke siguen en modo monitor.
- **Riesgo residual:** el host APIM configurado sigue sin resolver. El backend funciona con una URL operativa, pero hay que confirmar con G6 la URL definitiva antes de un redespliegue o de la demo.
- **Efecto en CI/CD:** el deployment `e73ba39` terminó en `SUCCESS` y la verificación post-despliegue quedó verde. Un fallo de G6 ya no bloquea un deployment (#298).

## 4. Límites y riesgos

- **#313 (P1, abierta):** el código para consumir G7 por API Management está mergeado (#314), pero falta configurar en Railway `SECURITY_BASE_URL`, `SECURITY_FALLBACK_BASE_URL` y `SECURITY_SUBSCRIPTION_KEY` y verificar login con arranque en frío. Hoy producción sigue usando la URL directa de G7.
- **#283, #284, #286, #287, #288, #289, #308:** cerrados y desplegados (guardia 403, doble barrera, idempotencia por cliente, cookies, correo enmascarado, uploads y OpenAPI por Kong).
- **ZAP/IDOR:** el informe de seguridad declara el ZAP pasivo y la prueba IDOR autenticada como limitación; el código tiene doble barrera e idempotencia por cliente.
- **Demo:** G6 ya no bloquea el catálogo, pero falta una cuenta de prueba verificada y el ensayo/grabación de la demo. El guion está en [`demo/guion-demo-final.md`](../demo/guion-demo-final.md).
- **SMTP/Storage:** SMTP `fake` es una excepción declarada; Storage está en `supabase`.
- **Observabilidad:** `/metrics` es interno (403 directo, sin ruta Kong); faltan dashboard, trazas, RUM y las reglas A1/A2/A5/A6.
- **Monitoreo vs gate:** `source.checkSuites=true` en backend y consumer sigue esperando todos los check suites; el owner debe decidir si lo desactiva o mueve el deploy a GitHub Actions (#298).

## 5. Cómo re-verificar

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://g3-chatbot-frontend.vercel.app/
curl -s https://g3-chatbot-backend.up.railway.app/health
curl -s https://g3-chatbot-gateway-production.up.railway.app/health/ready
curl -s https://g3-chatbot-gateway-production.up.railway.app/health/dependencies
curl -s https://g3-chatbot-gateway-production.up.railway.app/openapi.json | Select-Object -First 1
curl -s "https://g3-chatbot-gateway-production.up.railway.app/api/v1/catalogo/productos?pagina=1&tamanio=10"
curl -s "https://g3-chatbot-gateway-production.up.railway.app/api/v1/catalogo/promociones"
curl -sI https://g3-chatbot-gateway-production.up.railway.app/health
curl -s -o /dev/null -w "%{http_code}\n" https://g3-chatbot-backend.up.railway.app/api/v1/sesion/perfil
```

El último comando debe devolver **403**; el mismo path por Kong o por Vercel debe devolver **401**. `/metrics` directo también debe devolver **403**: es interno.

## 6. Enlaces

[`operacion/observabilidad-alertas.md`](observabilidad-alertas.md), [`operacion/despliegues-railway.md`](despliegues-railway.md), [`evidencia-hito-6.md`](../evidencia-hito-6.md), [`ux/evidencia-ui-ux.md`](../ux/evidencia-ui-ux.md), [`seguridad/informe-pruebas-seguridad.md`](../seguridad/informe-pruebas-seguridad.md).
