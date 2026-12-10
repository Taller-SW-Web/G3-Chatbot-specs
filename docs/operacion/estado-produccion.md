# Estado de producción — Canal Chatbot G3

> **Snapshot:** 2026-12-09 (UTC). No es un monitoreo continuo; re-verificar antes de la demo.
> **Commits:** backend `4c5178f`, frontend `89016a2`; specs `31146b6`.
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
| `GET .../api/v1/catalogo/productos` | **200** con productos | G6 operativo; catálogo con datos reales |
| `GET .../api/v1/catalogo/promociones` | **200** con promociones | G6 operativo |
| G6 host `apim-g6-productos-chile.azure-api.net` | **NXDOMAIN** | El APIM configurado no resuelve; el backend usa una URL operativa |
| `Verify production` (`4c5178f`) | ✅ run `47625310216` | Liveness/OpenAPI/readiness/guardia/frontend/catálogo en verde |
| `Daily production smoke` | ✅ run `47625415827` | Cerró la alerta #316 |
| Alertas de monitoreo | ✅ #306 y #316 cerradas | G6 y cold starts de G7 resueltos |

## 2. Estado por componente

| Componente | Estado | Nota |
|---|---|---|
| Frontend Vercel | ✅ 200 | `89016a2`, con fixes AA de #223/#224/#227; proxy a Kong verificado (`x-gateway: kong`) |
| Backend Railway | ✅ health 200; directo 403 | Deploy `4c5178f` en `SUCCESS`; `emailMode=fake`; precalentamiento de tokens de G7 |
| Kong | ✅ 3.9.5 | Rate limit, OpenAPI y `X-Gateway-Secret` inyectado |
| PostgreSQL/Supabase | ✅ ready | `database: up` |
| G7 Seguridad | ✅ real + APIM | #313 cerrada: APIM con clave de suscripción y respaldo directo; `SECURITY_TIMEOUT_SECONDS=5` |
| G5 Ventas/Postventa | ✅ certificado | Cold start en Postventa (timeout de 1,5 s en el probe); precalentar antes de la demo |
| G6 Productos | ✅ operativo | Catálogo y promociones 200; el APIM configurado sigue en NXDOMAIN y hay que mantener la URL operativa |
| G2 Despacho | 🟡 contrato | No verificado en vivo |
| RabbitMQ/consumidor | 🟡 evidencia 2026-11-27 | Re-verificar al HEAD antes de la demo |
| SMTP | ❌ `fake` | No envía correo real; excepción declarada |
| Adjuntos | ✅ `supabase` | Bucket y variables configurados; verificar en la demo |
| Observabilidad | 🟡 parcial | `/health/dependencies`, alerta por issue y `/metrics` interno; sin dashboard, trazas ni RUM |
| CI/CD | ✅ | `4c5178f` desplegado; `Verify production` verde; monitoreo separado del gate (#298); cero PRs abiertos |

## 3. Incidentes resueltos

- **G6 (2026-11-29 → 2026-12-05):** el APIM `apim-g6-productos-chile.azure-api.net` quedó en NXDOMAIN y el Container App directo devolvía 404 “Unavailable”. G6 volvió a responder; catálogo y promociones dan 200 y la alerta [#306](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/306) se cerró.
- **Cold starts de G7 (2026-12-05):** cinco 503 del catálogo por renovación perezosa de tokens. #317 agregó precalentamiento cada 60 s, locks por scope/audiencia, renovación anticipada, keepalive y timeout primario de 3 s. La alerta [#316](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/316) se cerró con el smoke verde.
- **APIM de G7 (#313):** el código para enviar `Ocp-Apim-Subscription-Key` está mergeado (#314), las specs/ADR están actualizadas (#151) y la configuración se verificó; la URL directa queda como respaldo.

## 4. Límites y riesgos

- **G6/APIM:** el host APIM configurado sigue en NXDOMAIN; el backend usa una URL operativa. Confirmar la definitiva con G6 antes de un redespliegue.
- **Demo:** falta una cuenta de prueba verificada y el ensayo/grabación del recorrido completo. El guion está en [`demo/guion-demo-final.md`](../demo/guion-demo-final.md).
- **Observabilidad:** `/metrics` es interno (403 directo, sin ruta Kong); faltan dashboard, trazas, RUM y las reglas A1/A2/A5/A6.
- **SMTP:** `EMAIL_MODE=fake` es una excepción declarada.
- **ZAP/IDOR:** el informe de seguridad declara el ZAP pasivo y la prueba IDOR autenticada como limitación; el código tiene doble barrera e idempotencia por cliente.
- **Monitoreo vs gate:** `source.checkSuites=true` sigue esperando todos los check suites; el owner debe decidir si lo desactiva o mueve el deploy a GitHub Actions (#298).
- **Roster:** el repositorio documenta 7 cuentas; el brief habla de 6.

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
