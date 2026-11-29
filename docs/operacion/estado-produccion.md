# Estado de producción — Canal Chatbot G3

> **Snapshot:** 2026-11-29 23:10 UTC. No es un monitoreo continuo; re-verificar antes de la demo.
> **Commits:** backend `ef195cb`, frontend `0c24277`; specs `af25cce`.
> **Regla:** este documento declara el estado real, incluido lo que está degradado. No reemplaza los runbooks.

## 1. Checks de solo lectura

| Check | Resultado | Lectura |
|---|---|---|
| `GET https://g3-chatbot-frontend.vercel.app/` | **200** | Frontend vivo |
| `GET https://g3-chatbot-backend.up.railway.app/health` | **200** `{"status":"ok","emailMode":"fake"}` | Liveness; correo simulado |
| `GET .../health/ready` | **200** `{"status":"ok","database":"up"}` | DB responde |
| `GET .../openapi.json` | **200**, 47 paths | Contrato servido |
| `GET .../docs` | **200** | Swagger |
| Kong `https://g3-chatbot-gateway-production.up.railway.app/health` | **200**, `Via: 1.1 kong/3.9.5` | Gateway vivo |
| `GET .../api/v1/sesion/perfil` directo | **401** | Auth funciona; **no** es 403 de gateway (#283) |
| `GET .../api/v1/chat/conversaciones` directo | **200/201** | Bypass del gateway confirmado (#283) |
| `GET .../api/v1/catalogo/productos` | **503** `SERVICIO_NO_DISPONIBLE` + `correlationId` | G6 no disponible; ya no se propaga 404 en la colección |
| `GET .../api/v1/catalogo/promociones` | **503/404** | G6 no disponible |
| G6 host `api-gateway.calmgrass-...` | HTML “Azure Container App - Unavailable” (`404`) | G6 caído/detenido, no es el backend de G3 |
| `Verify production` (`ef195cb`) | ✅ run `46191664178` | Solo `/health` y OpenAPI |
| `Production health` / `Catalog warm-up` | ❌ runs `46298066882`, `46221270792` | Catálogo 503; el commit `ef195cb` queda rojo por monitoreo |

## 2. Estado por componente

| Componente | Estado | Nota |
|---|---|---|
| Frontend Vercel | ✅ 200 | Producción desde `development` |
| Backend Railway | ✅ health/ready 200 | `emailMode=fake` |
| Kong | ✅ 3.9.5 | Rate limit y OpenAPI |
| PostgreSQL/Supabase | ✅ ready | `database: up` |
| G7 Seguridad | ✅ real | Auth/JWT/MFA; no re-ejecutado con sesión real |
| G5 Ventas/Postventa | ✅ certificado | Cold start posible; acta G5 |
| G6 Productos | ❌ caído | Catálogo 404/503 |
| G2 Despacho | 🟡 contrato | No verificado en vivo |
| RabbitMQ/consumidor | 🟡 evidencia 2026-11-27 | No re-verificado al HEAD |
| SMTP | ❌ `fake` | No envía correo real |
| Adjuntos | 🟡 `local` | Volumen efímero |
| Observabilidad | ❌ mínima | Sin métricas/dashboard/alertas |
| CI/CD | ✅ build/deploy; ⚠️ monitoreo | `ef195cb` desplegó en `SUCCESS`; el commit está rojo por smoke/keep-alive de G6 (#298) |

## 3. Incidente activo: catálogo/G6

- El 2026-11-29 03:38 UTC el workflow `Catalog warm-up` [46221270792](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46221270792) falló con 404.
- El BFF devuelve 404/503; el detalle devuelve 409 `PRODUCTO_NO_DISPONIBLE` con `detail: RECURSO_NO_ENCONTRADO`.
- El host de G6 devuelve “Azure Container App - Unavailable”, lo que apunta a un servicio detenido/no desplegado, no a Kong.
- **Impacto:** home, catálogo, búsqueda, carrito y checkout con datos reales; E2E real 1/3.
- **Acción:** H6-00/H6-01: restaurar G6 o cambiar `PRODUCTS_BASE_URL`; mapear el fallo a 503 `SERVICIO_NO_DISPONIBLE`, no a 404. Mientras tanto, fallback declarado.
- **Efecto en CI/CD:** el 2026-11-28 `ef195cb` desplegó backend y consumer en `SUCCESS`; el 2026-11-29 el smoke y el warm-up fallaron por el catálogo y dejaron check runs rojos sobre el commit. `Verify production` pasó porque solo miraba `/health` y OpenAPI. No es un fallo de build ni de despliegue (#298).

## 4. Límites y riesgos

- **#283:** backend público sin `X-Gateway-Secret`; configurar el secreto y cerrar el dominio o exigir el header.
- **#284:** devoluciones sin doble barrera antes de G5.
- **#288:** `FakeEmailSender` registra el correo completo.
- **SMTP/Storage:** excepciones aceptadas con riesgo; declararlas en la demo.
- **Observabilidad:** `/health` no detecta el catálogo caído; el warm-up es el único indicador.
- **Monitoreo vs gate:** `source.checkSuites=true` en backend y consumer hace que Railway espere todos los check suites; un smoke rojo por G6 puede dejar un deployment en `WAITING`/`SKIPPED`. Se separa en #298.
- **Datos:** no usar datos reales en la demo; el correo es fake.

## 5. Cómo re-verificar

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://g3-chatbot-frontend.vercel.app/
curl -s https://g3-chatbot-backend.up.railway.app/health
curl -s https://g3-chatbot-backend.up.railway.app/health/ready
curl -s "https://g3-chatbot-backend.up.railway.app/api/v1/catalogo/productos?pagina=1&tamanio=10"
curl -sI https://g3-chatbot-gateway-production.up.railway.app/health
curl -s -o /dev/null -w "%{http_code}\n" https://g3-chatbot-backend.up.railway.app/api/v1/sesion/perfil
```

## 6. Enlaces

[`operacion/observabilidad-alertas.md`](observabilidad-alertas.md), [`operacion/despliegues-railway.md`](despliegues-railway.md), [`evidencia-hito-6.md`](../evidencia-hito-6.md), [`seguridad/informe-pruebas-seguridad.md`](../seguridad/informe-pruebas-seguridad.md).
