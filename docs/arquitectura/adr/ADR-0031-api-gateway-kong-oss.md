# ADR-0031: Kong OSS en modo DB-less como API Gateway delante del backend

## Estado

Aceptada; enmendada el 2026-12-09 (API Management con Kong Konnect; ver [Enmienda](#enmienda-2026-12-09-api-management-con-kong-konnect)) y el 2026-12-11 (`key-auth` fuera de decK; ver [Enmienda](#enmienda-2026-12-11-key-auth-fuera-del-alcance-de-deck))

## Fecha

2026-11-26

## Contexto

- El Hito 5 exige "uso de API Management y mecanismo asincrónico entre microservicios" (`odd/tasks/hito-5.md`, entregable 4). Hasta esta fecha el canal no cuenta con un API Gateway: solo expone el prefijo `/api/v1` en FastAPI, un limitador de tasa en memoria (`src/shared/infrastructure/http/dependencies/rate_limiter.py`), exportación estática de `docs/openapi.json` y el proxy de mismo origen de Next.js ([ADR-0023](ADR-0023-proxy-del-frontend-hacia-la-api-mismo-origen.md)).
- El frontend (Next.js en Vercel) envía todas las peticiones del navegador a `/api/*` y las reenvía mediante `rewrites` hacia la variable de servidor `API_PROXY_TARGET` ([ADR-0023](ADR-0023-proxy-del-frontend-hacia-la-api-mismo-origen.md)). Ese mismo origen permite conservar cookies de primera parte (`chat_sid` con `SameSite=Lax`, y `chat_rt`/`chat_chg` con `SameSite=Strict`, [ADR-0008](ADR-0008-access-token-en-localstorage-y-refresh-en-cookie.md)) sin configurar CORS.
- La respuesta del asistente se transmite por **Server-Sent Events (SSE)** en la respuesta `200 text/event-stream` de `POST /api/v1/chat/conversaciones/{id}/mensajes` ([ADR-0021](ADR-0021-streaming-por-sse-en-la-respuesta-del-post.md)). Cualquier capa intermedia delante del backend no debe almacenar en búfer esa respuesta ni cortarla antes de que concluya el turno del LLM.
- El backend corre en Railway (plan Hobby, presupuesto de USD 5 al mes, [ADR-0020](ADR-0020-despliegue-en-railway-vercel-y-supabase.md)) y despliega producción desde `development`. No se dispone de cuenta persistente en AWS ni en Azure.
- El backend ya implementa validación de JWT con JWKS dinámico de Seguridad (G7), introspección en vivo para el checkout (SPEC-14) y endpoints públicos/anónimos con `chat_sid`. Además, mantiene reglas de rate limiting por IP (`login`, `registro`, `chat`, `adjuntos`, `reacciones`, `sugerencias`) y por campo del cuerpo JSON (`email` en registro y reenvío de verificación).

## Decisión

El canal Chatbot incorpora **Kong Gateway OSS (3.x) en modo DB-less declarativo** como capa de API Management delante del backend FastAPI.

### 1. Modo de operación y configuración declarativa

- Kong corre sin base de datos (`KONG_DATABASE=off`), cargado desde un archivo declarativo **`kong.yml`** versionado en el repositorio del backend (implementación en H5-G2).
- La Admin API se mantiene desactivada en producción (`KONG_ADMIN_LISTEN=off`) para reducir superficie de ataque; los cambios de rutas o políticas se hacen exclusivamente mediante PR sobre `kong.yml`.
- Se configura `KONG_PROXY_LISTEN=0.0.0.0:${PORT:-8000}` para respetar el puerto dinámico inyectado por Railway.

### 2. Despliegue, red y plan de reversa

- **Servicio propio en Railway:** Kong se despliega como un servicio independiente dentro del mismo proyecto de Railway que el backend FastAPI.
- **Tráfico interno hacia el backend:** Kong enruta las peticiones hacia el backend a través de la red privada de Railway (`http://<servicio-backend>.railway.internal:<puerto>`), de modo que el backend pueda dejar de exponerse directamente a Internet y todo el tráfico externo pase por el gateway.
- **Integración con Vercel ([ADR-0023](ADR-0023-proxy-del-frontend-hacia-la-api-mismo-origen.md)):** el proxy de Next.js (`next.config.ts`) no cambia su arquitectura de mismo origen; únicamente se actualiza `API_PROXY_TARGET` en Vercel (Production y Preview) para apuntar a la URL pública del servicio Kong. Las cookies de primera parte (`chat_sid`, `chat_rt`, `chat_chg`) y la ausencia de CORS se preservan intactas.
- **Reversa rápida:** si el gateway presenta una falla durante la demostración, basta con apuntar `API_PROXY_TARGET` de vuelta a la URL del backend (manteniendo un dominio de respaldo deshabilitable o reactivable en Railway) sin redeploy de código.

### 3. Rutas, streaming SSE y trazabilidad

- **Enrutamiento base y timeouts del *service*:** Kong declara el *service* `chatbot-backend` hacia FastAPI con `read_timeout: 90000` (90 s), `write_timeout: 60000` y `connect_timeout: 10000` para cubrir el ciclo de tool calling del LLM y los *cold starts* de los módulos externos (G5/G6). Expone el prefijo `/api/v1` y `/health` para monitoreo y pruebas de disponibilidad; cualquier ruta no declarada devuelve `404` desde el gateway.
- **Ruta dedicada para SSE ([ADR-0021](ADR-0021-streaming-por-sse-en-la-respuesta-del-post.md)):** en Kong, `read_timeout` pertenece al *service* (configurado arriba en 90 s; si en el futuro se requiere un timeout distinto solo para el chat, se declara un *service* dedicado para SSE), mientras que `response_buffering` se configura en la *route*. El endpoint `POST /api/v1/chat/conversaciones/{id}/mensajes` se declara con una *route* regex específica (`~/api/v1/chat/conversaciones/[^/]+/mensajes$`) con `response_buffering: false` para no almacenar en búfer el stream. El backend conserva `X-Accel-Buffering: no` en la respuesta SSE.
- **Límite de tamaño de carga:** se aplica el plugin `request-size-limiting` en el borde con tope de **6 MB** en rutas de carga de adjuntos/evidencias de SPEC-21 y SPEC-23 (el margen de 1 MB extra absorbe el *overhead* del envoltorio `multipart/form-data` respecto al límite de **5 MB** del archivo que valida el backend en `settings.attachment_max_bytes` y `MAX_EVIDENCE_BYTES`), y **1 MB** en el resto de rutas JSON para rechazar payloads abusivos antes de que alcancen a FastAPI.
- **Trazabilidad y verificación (H5-G2):** se habilita el plugin `correlation-id` (cabecera `X-Request-ID`, modo *echo* y generación si falta) y cabeceras estándar de Kong (`X-Kong-Proxy-Latency` / `Via` o cabecera explícita `X-Gateway: kong` mediante `response-transformer`). La prueba de integración de H5-G2 valida que las peticiones atraviesan el gateway inspeccionando estas cabeceras y el enrutamiento contra Kong en Docker.

### 4. Autenticación (pass-through hacia el BFF)

- Kong OSS **no valida JWT contra JWKS ni realiza introspección**. El plugin `jwt` gratuito de Kong OSS exige secretos/claves estáticas por consumidor y no soporta descubrimiento ni rotación automática por JWKS (`/.well-known/jwks.json`), funcionalidad reservada a Kong Enterprise (OIDC). Además, el canal mezcla rutas anónimas (`chat_sid`), login/registro y validación en tiempo real por introspección en checkout (SPEC-14).
- En consecuencia, Kong opera en modo **pass-through** para `Authorization: Bearer <accessToken>` y las cookies `Cookie` / `Set-Cookie` (`chat_sid`, `chat_rt`, `chat_chg`), delegando la autenticación, la validación de rol `CLIENTE` y la introspección en `JwksTokenValidator` y `CheckoutGuard` dentro de FastAPI. Kong protege el borde mediante enrutamiento explícito, rate limiting y límites de tamaño.

### 5. Rate limiting en el borde (H5-G3)

- **Defensa en profundidad sin cambiar el contrato HTTP:** las reglas de aplicación en `rate_limiter.py` **se conservan en el backend**, de modo que los límites de negocio y las respuestas `429` en formato `application/problem+json` con `code` permanecen intactos para el frontend. Kong agrega el plugin `rate-limiting` (`policy: local`, adecuado para la topología de una sola instancia en Railway; si se escalan réplicas de Kong, se migra a `policy: redis`) como **tope perimetral** por IP en el borde para frenar abuso antes de consumir recursos de FastAPI.
- **IP real del cliente detrás de Vercel:** dado que las peticiones llegan desde el proxy de Vercel ([ADR-0023](ADR-0023-proxy-del-frontend-hacia-la-api-mismo-origen.md)), Kong se configura con `KONG_TRUSTED_IPS=0.0.0.0/0,::/0`, `KONG_REAL_IP_HEADER=X-Forwarded-For` y `KONG_REAL_IP_RECURSIVE=on` para que el conteo se haga sobre la IP del cliente y no sobre la IP de salida de Vercel.
- **Políticas perimetrales en Kong** (usando únicamente ventanas nativas del plugin `rate-limiting`: `second`, `minute`, `hour`, `day`, `month`, `year`):

| Ruta / alcance | Tope perimetral en Kong (`rate-limiting`) | Regla de aplicación en `rate_limiter.py` (conservada) |
|---|---|---|
| Global `/api/v1` | `minute: 120` por IP | *(nuevo tope perimetral global)* |
| `POST /api/v1/sesion/login` | `minute: 15` por IP | `LOGIN_PER_IP` (10 req/min) |
| `POST /api/v1/sesion/registro` | `minute: 5`, `hour: 30` por IP | `REGISTER_PER_IP` (5 req / 10 min, ventana exacta solo en backend) |
| `POST /api/v1/chat/conversaciones/*/mensajes` | `minute: 25` por IP | `CHAT_MESSAGES_PER_MINUTE` (20 req/min) |
| `POST /api/v1/chat/conversaciones/*/adjuntos` | `minute: 15` por IP | `ATTACHMENT_UPLOADS_PER_MINUTE` (10 req/min) |
| `POST /api/v1/mensajes/*/reaccion` | `minute: 35` por IP | `REACTIONS_PER_MINUTE` (30 req/min) |
| `POST /api/v1/sugerencias` | `hour: 10` por IP | `SUGGESTIONS_PER_HOUR` (5 req/hora) |

- **Reglas exclusivas del backend:** además de las ventanas no nativas de Kong (como 10 min en `REGISTER_PER_IP`), las reglas indexadas por un campo del cuerpo JSON (`REGISTER_DEBOUNCE_PER_EMAIL` y `RESEND_PER_EMAIL`) permanecen exclusivamente en `rate_limiter.py`.
- **Formato de respuesta `429`:** en uso normal el límite de aplicación del backend responde primero con `application/problem+json` y `code`. Si un cliente supera el tope perimetral (por ejemplo el global de 120 req/min), Kong corta la petición en el borde con `429 Too Many Requests`, cabeceras `RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset` y `Retry-After`, y cuerpo JSON `{"message": "API rate limit exceeded"}`.

### 6. Publicación de OpenAPI (H5-G3)

- Kong OSS no incluye Developer Portal (característica de Kong Konnect/Enterprise).
- Para publicar el contrato a través del gateway, Kong expone rutas explícitas de solo lectura (`/openapi.json` y `/docs` o `/redoc`) hacia la especificación OpenAPI servida por el backend (alineada con `docs/openapi.json` y verificada por el gate de CI `export_openapi.py --check`), bajo un límite de tasa propio y sin exponer rutas internas.

### 7. Límites

- Este ADR **no** cambia las llamadas salientes del backend hacia los otros grupos (G2, G5, G6, G7), que siguen siendo REST directas ([ADR-0010](ADR-0010-integracion-sincrona-por-api-sin-eventos.md)).
- Este ADR **no** introduce Kong Enterprise, Kong Konnect ni Redis; si el tráfico requiere varias réplicas de Kong, la migración a `policy: redis` se documentará en un ADR posterior.
- La implementación del contenedor Kong, `kong.yml`, despliegue en Railway, cambio de `API_PROXY_TARGET` en Vercel y pruebas de integración corresponden a **H5-G2** y **H5-G3**.

## Alternativas consideradas

| Alternativa | Por qué se descartó |
|---|---|
| Kong OSS con base de datos PostgreSQL (*estándar, no documentada*) | Agrega migraciones, esquema propio y acoplamiento a la BD sin necesidad real para un conjunto acotado de rutas; DB-less versiona la configuración en Git y arranca en segundos |
| KrakenD (*no documentada*) | Orientado a agregación/BFF; es más rígido con el *pass-through* transparente de cookies y streaming SSE |
| Apache APISIX (*no documentada*) | Requiere `etcd` en su topología estándar; introduce un servicio adicional que operar en Railway dentro del plazo del Hito 5 |
| NGINX puro / Traefik / Caddy (*no documentada*) | Son *reverse proxies* o controladores de ingress, no plataformas de API Management; carecen del modelo declarativo de servicios, rutas y plugins de gestión de APIs exigido por el entregable |
| AWS API Gateway / Azure APIM | Descartados por [ADR-0020](ADR-0020-despliegue-en-railway-vercel-y-supabase.md): no hay cuenta cloud persistente y añaden latencia cross-cloud hacia Railway |

## Consecuencias

**Positivas**
- Cumple el entregable 4 de API Management con un gateway estándar de industria, declarativo y reproducible en Docker (CI y local) y en Railway.
- Centraliza el enrutamiento, el rate limiting perimetral, el control de tamaño de payloads, la trazabilidad (`X-Request-ID`) y la publicación de OpenAPI en una sola puerta de entrada.
- Mantiene intacto el esquema de mismo origen y cookies de primera parte de [ADR-0023](ADR-0023-proxy-del-frontend-hacia-la-api-mismo-origen.md), sin necesidad de CORS ni cambios en la lógica de sesión del frontend.
- Permite cerrar el acceso público directo al backend usando la red privada de Railway.

**Negativas y riesgos aceptados**
- Agrega un salto de red y un nuevo punto de falla delante del backend (riesgo registrado en `odd/tasks/hito-5.md`). Mitigado con healthcheck y reversa rápida en `API_PROXY_TARGET`.
- Consumo adicional de memoria en Railway Hobby (~150–250 MB en reposo para Kong OSS).
- Con `policy: local`, el rate limit no es compartido si Kong escala a más de una réplica; se acepta para el despliegue de instancia única del Hito 5.
- Con `KONG_TRUSTED_IPS=0.0.0.0/0,::/0` y `KONG_REAL_IP_HEADER=X-Forwarded-For`, un cliente que llame directamente a la URL pública de Kong puede falsificar la cabecera `X-Forwarded-For` y evadir el límite perimetral por IP. No supone una regresión respecto al estado previo (el backend ya lee el primer salto de `X-Forwarded-For` en `rate_limiter.py:41-46`); si se requiere cerrar ese vector más adelante, se restringe el tráfico entrante a Vercel o se exige una cabecera secreta compartida entre el proxy y Kong.
- Las respuestas `429` emitidas por el tope perimetral de Kong no usan `application/problem+json` con `code` (a diferencia de los límites de aplicación conservados en FastAPI).
- Kong OSS no valida JWKS ni ofrece Developer Portal gestionado; la autenticación permanece en el BFF y OpenAPI se publica por rutas dedicadas en el gateway.

## Referencias

- [ADR-0008](ADR-0008-access-token-en-localstorage-y-refresh-en-cookie.md), [ADR-0020](ADR-0020-despliegue-en-railway-vercel-y-supabase.md), [ADR-0021](ADR-0021-streaming-por-sse-en-la-respuesta-del-post.md), [ADR-0023](ADR-0023-proxy-del-frontend-hacia-la-api-mismo-origen.md), [ADR-0030](ADR-0030-rabbitmq-como-mecanismo-asincrono-del-outbox.md)
- [`odd/tasks/hito-5.md`](../../../odd/tasks/hito-5.md) (tareas H5-G1, H5-G2, H5-G3 y riesgos)
- [`docs/arquitectura/c4.md`](../c4.md) (contenedores y vista de despliegue)
- [`docs/contratos-integracion.md`](../../contratos-integracion.md) (§1 cookies y §2 API propia)
- Backend (lectura, 2026-11-26): `src/shared/infrastructure/http/dependencies/rate_limiter.py`, `docs/openapi.json`
- Frontend (lectura, 2026-11-26): `next.config.ts`

## Enmienda (2026-12-09): API Management con Kong Konnect

La decisión original se conserva como historia. Esta enmienda precisa el alcance de API Management y, en lo que se contradiga, prevalece sobre las afirmaciones de las secciones 4 y 6, sobre el punto de la sección 7 que excluye Kong Konnect y sobre la consecuencia negativa «Kong OSS no valida JWKS ni ofrece Developer Portal gestionado». Origen: specs#157 (specs#158 duplicada), backend#323 (PR backend#324) y frontend#234 (PR frontend#235).

### Contexto de la enmienda

En la presentación del Hito 5 el docente observó que Kong OSS en modo DB-less cubre solo la capa de API Gateway (Data Plane: enrutamiento, rate limiting por IP, SSE, cabeceras) y no un API Management completo: faltan un Control Plane visual, un Developer Portal, la gestión de consumidores, suscripciones y API keys, y la analítica de uso de la API.

### Decisión de la enmienda

- **Mismo contenedor, imagen distinta.** Se conserva el servicio Kong en Railway y se actualiza la imagen a `kong/kong-gateway:3.9` (modo Free). Pasa a operar en **modo híbrido como Data Plane** (`KONG_ROLE=data_plane`, `KONG_KONNECT_MODE=on`, mTLS con `cluster_mtls=pki`) conectado al Control Plane SaaS de **Kong Konnect** (plan Free).
- **Qué aporta Konnect:** Gateway Manager (rutas y plugins), Developer Portal que publica `docs/openapi.json`, Consumers y API Keys, y Analytics.
- **Selección por `GATEWAY_MODE`:**
  - `dbless` (valor por defecto): CI, desarrollo local y reversa inmediata; lee `gateway/kong.yml.template`, como en la decisión original.
  - `konnect`: Data Plane conectado a Konnect. Falla en modo cerrado (el contenedor no arranca) si falta alguna de `KONG_CLUSTER_CONTROL_PLANE`, `KONG_CLUSTER_TELEMETRY_ENDPOINT`, `KONG_CLUSTER_CERT` (o `KONG_CLUSTER_CERT_B64`) y `KONG_CLUSTER_CERT_KEY` (o `KONG_CLUSTER_CERT_KEY_B64`).
- **Certificados y secretos:** el certificado cliente y su clave viven solo en variables de Railway; se escriben en tiempo de ejecución con la clave en modo 600 y nunca se versionan. `KONG_TRUSTED_IPS` sigue restringido a rangos privados y la Admin API permanece desactivada.
- **Fuente de verdad de la configuración:** `gateway/kong.yml.template` se sincroniza con el Control Plane de Konnect mediante decK (GitOps), conservando la ruta SSE sin búfer, los rate limits y los timeouts de la decisión original.
- **Requisito obligatorio en modo `konnect`:** el plugin global `request-transformer` que elimina cualquier `X-Gateway-Secret` enviado por el cliente e inyecta `GATEWAY_SHARED_SECRET` **debe configurarse en el Control Plane**. En modo `dbless` lo inyecta `entrypoint.sh`; en modo `konnect` no ocurre. Sin este plugin, FastAPI rechaza todo el tráfico con `403 GATEWAY_REQUIRED`.
- **Consumidor registrado:** el frontend Next.js en Vercel es el consumidor `g3-chatbot-frontend`, con `key-auth`. Su clave es `GATEWAY_API_KEY`, solo de servidor (nunca `NEXT_PUBLIC_*`), y se inyecta como cabecera `apikey` únicamente en `/api/v1/*` antes del `rewrite` hacia el gateway. Sobrescribe cualquier `apikey` enviada por el cliente y no se expone al navegador. El proxy de mismo origen de [ADR-0023](ADR-0023-proxy-del-frontend-hacia-la-api-mismo-origen.md) no cambia.
- **Orden de activación sin caída:** primero definir `GATEWAY_API_KEY` en Vercel y después habilitar `key-auth` sobre `/api/v1` en Konnect.

### Plan de reversa

1. **`konnect` → `dbless`:** definir `GATEWAY_MODE=dbless` en el servicio Railway `G3-Chatbot-gateway` y volver a desplegar. `BACKEND_UPSTREAM_URL` se mantiene configurada para este caso.
2. **Gateway → backend directo:** sin cambios respecto a la sección 2 de la decisión original.

### Alternativas consideradas en la enmienda

| Alternativa | Por qué se descartó |
|---|---|
| Mantener solo Kong OSS DB-less | No cubre el requisito de API Management (Control Plane visual, Developer Portal, consumidores y API keys, analítica) |
| Otro producto de API Management | Obligaría a reemplazar el gateway y a revalidar el streaming SSE y el contrato con el frontend |
| Control Plane de Kong autoalojado con base de datos | Mayor costo operativo (base de datos, migraciones y un servicio adicional) frente a un Control Plane SaaS gratuito |

### Consecuencias de la enmienda

**Positivas**
- Cubre las capacidades de API Management exigidas: Control Plane, Developer Portal, gestión de consumidores y API keys, y analítica.
- No cambia el recorrido de red ni el esquema de mismo origen; la reversa a `dbless` es una variable y un redeploy.

**Negativas y riesgos aceptados**
- El secreto compartido `GATEWAY_SHARED_SECRET` queda también almacenado en Kong Konnect (SaaS de un tercero), porque el plugin `request-transformer` de Konnect lo contiene. Se acepta como compromiso.
- Dependencia de un servicio SaaS externo para la gestión de la configuración (el Data Plane sigue atendiendo tráfico con su última configuración si el Control Plane no está disponible, y `dbless` permite recuperar el control local).
- Más variables y secretos que operar en Railway y Vercel (`KONG_CLUSTER_*`, `GATEWAY_API_KEY`).
- Omitir el plugin de inyección de `X-Gateway-Secret` en Konnect deja el canal fuera de servicio (`403 GATEWAY_REQUIRED`).

### Evidencia en producción (2026-12-10, specs#157)

- **Developer Portal:** <https://f0c75d8c76d5.us.kongportals.com/> (responde `200`).
- **Data Plane:** el Control Plane `g3-chatbot-prod` muestra un nodo `3.9.1.2` en estado «Connected», «In sync» y «Compatible» (despliegue de Railway `10828123`). Captura: [data plane connected](../capturas/konnect-2026-12-10-data-plane-connected.png).
- **Consumidor y API key:** `key-auth` activo en las siete rutas `/api/v1/*` (solo cabecera `apikey`, `hide_credentials: true`, sin `key_in_query`). El consumidor `g3-chatbot-frontend` usa la API key que el proxy de Next.js inyecta desde `GATEWAY_API_KEY`.
- **Analytics:** en las últimas 6 horas el consumidor `g3-chatbot-frontend` registra 24 peticiones en la ruta `chatbot-api-v1`, 3 respuestas `401` (intentos de autenticación fallidos), ningún `5xx` y una latencia media de 2058 ms. Capturas: [resumen](../capturas/konnect-2026-12-10-consumer-analytics-resumen.png), [peticiones](../capturas/konnect-2026-12-10-consumer-peticiones.png), [latencia, rutas y errores](../capturas/konnect-2026-12-10-consumer-latencia-rutas-errores.png), [errores de autenticación](../capturas/konnect-2026-12-10-consumer-errores-autenticacion.png).
- **Pruebas en vivo (2026-12-10):**

  | Petición | Resultado |
  |---|---|
  | `GET /health` directo al gateway | `200` |
  | `GET /api/v1/catalogo/productos` directo, sin `apikey` | `401` |
  | Igual, con una `apikey` inválida | `401` |
  | Igual, con la clave en la query (`?apikey=`) | `401` |
  | `GET /api/v1/catalogo/productos` vía `g3-chatbot-frontend.vercel.app` | `200` |
  | `POST /api/v1/chat/conversaciones` vía Vercel (prueba de SebJoq21) | `201` |

### Referencias de la enmienda

- specs#157; backend#323 y PR backend#324; frontend#234 y PR frontend#235.
- [ADR-0023](ADR-0023-proxy-del-frontend-hacia-la-api-mismo-origen.md).

## Enmienda (2026-12-11): `key-auth` fuera del alcance de decK

La decisión original y la enmienda del 2026-12-09 se conservan como historia. Esta enmienda precisa la «Fuente de verdad de la configuración» de la enmienda anterior: el template no describe todo lo que el Control Plane necesita, y en lo que se contradiga prevalece sobre ella. Origen: backend#364 (prioridad P1, seguridad) y backend#355 (alerta de producción, falso positivo).

### Contexto de la enmienda

`key-auth`, el consumidor `g3-chatbot-frontend` y su credencial existen solo en el Control Plane de Konnect. `gateway/kong.yml.template` no los contiene y la sincronización con decK se ejecutaba sin filtro de etiquetas. `deck gateway sync` borra del Control Plane las entidades que faltan en el archivo, por lo que la siguiente sincronización podía eliminar el plugin `key-auth` (dejar la API abierta) o el consumidor (responder `401` a todo el tráfico). Además, la reversa a `GATEWAY_MODE=dbless` renderiza el template sin `key-auth`, y los checks de producción no envían `apikey`, de modo que backend#355 alerta de forma permanente aunque el servicio funcione.

### Decisión de la enmienda

- **Etiqueta en todo el template.** Todas las entidades de `gateway/kong.yml.template` (servicio, rutas y plugins) llevan la etiqueta `g3-chatbot`, igual que el plugin `request-transformer` que se agrega a la sincronización y el que inyecta `entrypoint.sh` en modo `dbless`.
- **decK siempre con `--select-tag g3-chatbot`.** `deck gateway diff` y `deck gateway sync` solo leen y solo pueden borrar entidades con esa etiqueta. Las entidades sin etiqueta (plugin `key-auth`, consumidor `g3-chatbot-frontend` y su credencial) quedan invisibles para decK y se gestionan únicamente en Konnect.
- **`key-auth` en `dbless` condicionado a `GATEWAY_API_KEY`.** Si el entorno del gateway define `GATEWAY_API_KEY`, `entrypoint.sh` agrega `key-auth` (`key_names: [apikey]`, `hide_credentials: true`) a las siete rutas bajo `/api/v1` y el consumidor `g3-chatbot-frontend` con esa credencial, todo con la etiqueta `g3-chatbot`. `/health`, `/openapi.json`, `/docs` y `/redoc` permanecen abiertos. Sigue el patrón de `GATEWAY_SHARED_SECRET`. Si la variable no está definida, el gateway arranca sin `key-auth` y avisa por stderr (sin imprimir la clave), para no romper CI ni el arranque local.
- **Checks de producción con `apikey`.** `scripts/ci/production_checks.py` envía la cabecera `apikey` con el valor del secreto de GitHub Actions `GATEWAY_API_KEY`, solo a las peticiones dirigidas al gateway (nunca al backend ni al frontend) y sin registrarla.
- **Migración única.** Las entidades ya sincronizadas antes de esta enmienda no llevan la etiqueta. Antes del primer `sync --select-tag` se etiquetan una sola vez (con `deck gateway apply`, que no borra, o a mano en Gateway Manager), con revisión previa de `deck gateway diff`. El procedimiento está en `docs/operacion/gateway-kong.md` del backend.
- **Requisito de la reversa.** Para que la reversa a `dbless` conserve `key-auth`, `GATEWAY_API_KEY` debe estar definida en el servicio Railway `G3-Chatbot-gateway` con el mismo valor que la credencial de Konnect y que la variable del frontend.

### Alternativas consideradas en la enmienda

| Alternativa | Por qué se descartó |
|---|---|
| B: declarar `key-auth`, el consumidor y la credencial en el template y sincronizarlos con decK | La credencial quedaría en el archivo de sincronización (y en cualquier volcado de decK), y cada rotación de la clave exigiría una sincronización completa con riesgo de borrado |
| Sincronizar sin `--select-tag` y confiar en la revisión del diff | Un descuido en un solo `sync` abre la API o la deja fuera de servicio; la protección debe estar en el comando, no en la disciplina |
| Exigir `GATEWAY_API_KEY` en `dbless` (fallar si falta) | Rompería el arranque en CI y local, y las pruebas de integración del gateway |

### Consecuencias de la enmienda

**Positivas**
- Una sincronización de decK no puede borrar `key-auth`, el consumidor ni su credencial.
- La reversa a `dbless` conserva `key-auth` cuando `GATEWAY_API_KEY` está definida en Railway.
- Los checks de producción reflejan el estado real y backend#355 deja de ser un falso positivo.
- La clave no se versiona ni viaja en archivos de sincronización; rotarla no requiere un `sync`.

**Negativas y riesgos aceptados**
- Existe estado manual en Konnect que no está en el repositorio: plugin `key-auth` sobre las siete rutas `/api/v1`, consumidor `g3-chatbot-frontend` y su credencial, sin la etiqueta `g3-chatbot`. Debe documentarse y no recrearse desde el template (ver `docs/operacion/gateway-kong.md`).
- `dbless` sin `GATEWAY_API_KEY` deja `/api/v1` sin `key-auth`: la protección depende de definir la variable en Railway antes de usar la reversa.
- Un secreto más que rotar en cuatro sitios (Vercel, Railway, GitHub Actions y Konnect), con un orden de rotación definido.
- Se requiere una migración única de etiquetas; hasta ejecutarla, no debe correrse `sync --select-tag` (crearía entidades duplicadas o fallaría por nombres existentes).

### Referencias de la enmienda

- backend#364 (esta enmienda) y backend#355 (alerta de producción).
- [Enmienda 2026-12-09](#enmienda-2026-12-09-api-management-con-kong-konnect).
