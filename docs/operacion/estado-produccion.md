# Estado de producción — Canal Chatbot G3

> **Snapshot:** 2026-11-30 00:55 UTC. No es un monitoreo continuo; re-verificar antes de la demo.
> **Commits:** backend `e40ffad`, frontend `6109b47`; specs `e07b1e8`.
> **Regla:** este documento declara el estado real, incluido lo que está degradado. No reemplaza los runbooks.

## 1. Checks de solo lectura

| Check | Resultado | Lectura |
|---|---|---|
| `GET https://g3-chatbot-frontend.vercel.app/` | **200** | Frontend vivo |
| `GET https://g3-chatbot-backend.up.railway.app/health` | **200** `{"status":"ok","emailMode":"fake"}` | Liveness; correo simulado |
| `GET .../health/ready` | **200** `{"status":"ok","database":"up"}` | DB responde |
| `GET .../health/dependencies` | **200** `{"status":"degraded"}` | G7/G5 `up`; G6 `unreachable`; G5-M2 `timeout` |
| `GET .../metrics` | **200** `text/plain; version=0.0.4` | Métricas RED en proceso; sin scrape/dashboard |
| `GET .../openapi.json` | **200**, 49 paths | Contrato servido |
| `GET .../docs` | **200** | Swagger |
| Kong `https://g3-chatbot-gateway-production.up.railway.app/health` | **200**, `Via: 1.1 kong/3.9.5` | Gateway vivo |
| `GET .../api/v1/sesion/perfil` directo | **401** | Auth funciona; **no** es 403 de gateway (#283) |
| `GET .../api/v1/chat/conversaciones` directo | **200/201** | Bypass del gateway confirmado (#283) |
| `GET .../api/v1/catalogo/productos` | **503** `SERVICIO_NO_DISPONIBLE` + `correlationId` | G6 no disponible; ya no se propaga 404 en la colección |
| `GET .../api/v1/catalogo/promociones` | **503** `SERVICIO_NO_DISPONIBLE` | G6 no disponible |
| G6 host `api-gateway.calmgrass-...` | HTML “Azure Container App - Unavailable” (`404`) | G6 caído/detenido, no es el backend de G3 |
| `Verify production` (`e40ffad`) | ✅ run `46331452799` | Liveness/OpenAPI/readiness/frontend `ok`; catálogo `warn` (503); guardia `warn` (401, #283); run verde |
| `Catalog warm-up` | ✅ run `46331468341` | Modo monitor; no falla por G6 |
| Alerta de monitoreo | ✅ issue [#306](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/306) | Abierta por catálogo 503; se cierra al recuperarse |

## 2. Estado por componente

| Componente | Estado | Nota |
|---|---|---|
| Frontend Vercel | ✅ 200 | Producción desde `development` |
| Backend Railway | ✅ health/ready 200 | Deployment `e40ffad` en `SUCCESS`; `emailMode=fake` |
| Kong | ✅ 3.9.5 | Rate limit y OpenAPI |
| PostgreSQL/Supabase | ✅ ready | `database: up` |
| G7 Seguridad | ✅ real | Auth/JWT/MFA; no re-ejecutado con sesión real |
| G5 Ventas/Postventa | ✅ certificado | Cold start posible; acta G5 |
| G6 Productos | ❌ caído | Catálogo 404/503 |
| G2 Despacho | 🟡 contrato | No verificado en vivo |
| RabbitMQ/consumidor | 🟡 evidencia 2026-11-27 | No re-verificado al HEAD |
| SMTP | ❌ `fake` | No envía correo real |
| Adjuntos | 🟡 `local` | Volumen efímero |
| Observabilidad | 🟡 parcial | `/metrics`, `/health/dependencies`, verificación post-despliegue y alerta por issue; sin dashboard, trazas ni RUM |
| CI/CD | ✅ | Backend y consumer `e40ffad` en `SUCCESS`; `Verify production` verde con warnings; monitoreo separado del gate (#298) |

## 3. Incidente activo: catálogo/G6

- El 2026-11-29 03:38 UTC el workflow `Catalog warm-up` [46221270792](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46221270792) falló con 404.
- El BFF devuelve 404/503; el detalle devuelve 409 `PRODUCTO_NO_DISPONIBLE` con `detail: RECURSO_NO_ENCONTRADO`.
- El host de G6 devuelve “Azure Container App - Unavailable”, lo que apunta a un servicio detenido/no desplegado, no a Kong.
- **Impacto:** home, catálogo, búsqueda, carrito y checkout con datos reales; E2E real 1/3.
- **Acción:** H6-00/H6-01: restaurar G6 o cambiar `PRODUCTS_BASE_URL`; mapear el fallo a 503 `SERVICIO_NO_DISPONIBLE`, no a 404. Mientras tanto, fallback declarado.
- **Efecto en CI/CD:** `e40ffad` desplegó backend y consumer en `SUCCESS` el 2026-11-30 00:52 UTC. La verificación post-despliegue [46331452799](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46331452799) quedó verde con `liveness/openapi/readiness/frontend=ok`, `catalog=warn` y `gateway_guard=warn`; el warm-up [46331468341](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46331468341) corre en modo monitor. Un G6 caído ya no bloquea un deployment (#298).
- **Alerta activa:** issue [#306](https://github.com/Taller-SW-Web/G3-Chatbot-backend/issues/306) (`monitoreo-produccion`), abierta por el catálogo 503; se cerrará cuando el smoke vuelva a `ok`.

## 4. Límites y riesgos

- **#283:** backend público sin `X-Gateway-Secret`; el directo responde 401, no 403. El procedimiento seguro está documentado en el issue; falta el valor en Railway.
- **#284, #286, #287, #288, #289:** corregidos y desplegados en `e40ffad` (doble barrera de devoluciones, idempotencia por cliente, cookies en refresh inválido, correo enmascarado y límite de uploads).
- **SMTP/Storage:** excepciones aceptadas con riesgo; declararlas en la demo.
- **Observabilidad:** `/health` no detecta el catálogo caído; ahora lo hacen `/health/dependencies`, `/metrics` y la issue `monitoreo-produccion`. Sin dashboard ni trazas.
- **Monitoreo vs gate:** `source.checkSuites=true` en backend y consumer sigue esperando todos los check suites. Los workflows de monitoreo ya no fallan sobre el commit, pero el owner debe decidir si desactiva `checkSuites` o mueve el deploy a GitHub Actions (#298).
- **Datos:** no usar datos reales en la demo; el correo es fake.

## 5. Cómo re-verificar

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://g3-chatbot-frontend.vercel.app/
curl -s https://g3-chatbot-backend.up.railway.app/health
curl -s https://g3-chatbot-backend.up.railway.app/health/ready
curl -s https://g3-chatbot-backend.up.railway.app/health/dependencies
curl -s https://g3-chatbot-backend.up.railway.app/metrics | Select-Object -First 5
curl -s "https://g3-chatbot-backend.up.railway.app/api/v1/catalogo/productos?pagina=1&tamanio=10"
curl -sI https://g3-chatbot-gateway-production.up.railway.app/health
curl -s -o /dev/null -w "%{http_code}\n" https://g3-chatbot-backend.up.railway.app/api/v1/sesion/perfil
```

## 6. Enlaces

[`operacion/observabilidad-alertas.md`](observabilidad-alertas.md), [`operacion/despliegues-railway.md`](despliegues-railway.md), [`evidencia-hito-6.md`](../evidencia-hito-6.md), [`seguridad/informe-pruebas-seguridad.md`](../seguridad/informe-pruebas-seguridad.md).
