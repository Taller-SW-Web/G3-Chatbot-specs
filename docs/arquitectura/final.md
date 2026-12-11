# Arquitectura final — Canal Chatbot G3

> **Corte:** 2026-12-05.
> **Estado:** vista final vigente para el Hito 6. Complementa (no reemplaza) [`c4.md`](c4.md), que conserva los niveles C4 y la historia de decisiones.
> **Decisión:** monolito modular por capacidad ([ADR-0025](adr/ADR-0025-monolito-modular-por-capacidad.md)) con arquitectura hexagonal dentro de cada módulo.

## 1. Vista de contenedores

```mermaid
flowchart LR
  U[Cliente web/móvil] -->|HTTPS| FE[Frontend Next.js<br/>Vercel]
  FE -->|Proxy mismo origen + apikey| K[Kong Data Plane<br/>Railway]
  KC[Kong Konnect<br/>Control Plane SaaS] -.->|Configuración, mTLS| K
  K -->|REST/SSE| API[Backend FastAPI<br/>Railway]
  API -->|SQL| DB[(PostgreSQL<br/>Supabase)]
  API -->|Outbox relay| MQ[(RabbitMQ<br/>CloudAMQP)]
  MQ --> C[Consumidor<br/>proceso separado]
  C -->|SQL| DB
  C -->|REST/SMTP| EXT[G5 Ventas/Postventa<br/>G2 Despacho]
  API -->|REST| EXT
  API -->|HTTPS| G6[G6 Productos]
  API -->|HTTPS| G7[G7 Seguridad]
  API -->|HTTPS| LLM[Proveedor LLM]
  FE -.->|errores/trazas| OBS[Observabilidad<br/>health + logs; métricas/alertas pendientes]
  API -.->|logs/correlation| OBS
```

## 2. Componentes

| Componente | Responsabilidad | Tecnología / despliegue |
|---|---|---|
| Frontend | UI mobile-first, proxy same-origin, SSE, guards de sesión | Next.js en Vercel; `API_PROXY_TARGET` apunta a Kong |
| API Gateway / API Management | Rate limit perimetral, paso a FastAPI, SSE; Developer Portal, consumidores/API keys y analítica en Konnect | Kong Data Plane en Railway (`kong/kong-gateway:3.9`, `GATEWAY_MODE=konnect` o `dbless`) con Control Plane en Kong Konnect (ADR-0031, enmienda 2026-12-09) |
| Backend API | 8 módulos, REST `/api/v1`, SSE, OpenAPI, outbox relay | FastAPI en Railway; una o más réplicas |
| Worker/relay | Publica tareas del outbox en RabbitMQ | En el lifespan de la API; modo `direct` como fallback (ADR-0030) |
| Consumidor | Procesa eventos en proceso separado, reintentos/DLQ | `python -m src.infrastructure.consumer` en Railway |
| Base de datos | Persistencia propia (14 tablas + migraciones) | PostgreSQL/Supabase; Alembic en pre-deploy |
| Broker | Mensajería asíncrona entre API y consumidor | RabbitMQ/CloudAMQP |
| Almacenamiento | Adjuntos del chat | Supabase Storage en diseño; **producción: local con excepción** |
| LLM | Tool calling y streaming | OpenAI `gpt-6-luna`, con modo degradado |
| Observabilidad | Salud, logs, correlación | `/health`, `/health/ready`, logs; métricas/alertas **pendientes** |

## 3. Fronteras y reglas

- Cada módulo expone solo `public.py`/`public.ts`; no se importa el interior de otro módulo.
- `shared/` es kernel y requiere `cross-modulo`.
- El contrato manda: rutas, DTOs, errores y OpenAPI se actualizan juntos.
- El backend no acepta tráfico directo en producción: Kong es el camino normal (ADR-0031); #283 es la brecha abierta.
- El correo real no está configurado: `EMAIL_MODE=fake` es una excepción declarada.
- Los adjuntos en `local` son una excepción de producción; el diseño exige almacenamiento externo privado (ADR-0028).

## 4. Flujos

- **Compra:** frontend → Kong → `mod-cart`/`mod-checkout` → G6 (productos/stock), G2 (envío), G7 (auth), G5 (pedido/pago) → outbox → RabbitMQ → consumidor → G5/SMTP.
- **Postventa:** frontend → Kong → `mod-postventa` → G5 M2; doble barrera de titular/estado/plazo/evidencia (SPEC-21; #284 cerrada).
- **Chat:** frontend → Kong → `mod-chat` → LLM/tool registry → G6/G5/G7; SSE en la misma respuesta.
- **Async:** pago aprobado → outbox → RabbitMQ → consumidor; reintentos/DLQ; outbox retiene si el broker cae.

## 5. Estado real vs objetivo

| Elemento | Real hoy | Objetivo / brecha |
|---|---|---|
| Kong | Desplegado y verificado | Fail-closed verificado (#283 cerrado). Konnect (API Management) verificado el 2026-12-10: Developer Portal publicado, Data Plane «Connected», `key-auth` con el consumidor `g3-chatbot-frontend` y Analytics (evidencia en la enmienda de ADR-0031, specs#157) |
| Consumidor | Desplegado; evidencia 2026-11-27 | Re-verificar al HEAD y documentar redeploy |
| G6 | Operativo (catálogo y promociones 200) | APIM configurado sigue en NXDOMAIN; mantener la URL operativa |
| G5 | Certificado | Cold start; precalentar antes de demo |
| G7 | Real | APIM con clave de suscripción pendiente (#313); IDOR/ZAP autenticado como limitación |
| SMTP | `fake` | SMTP real o excepción ratificada |
| Storage | `supabase` | Bucket y variables configurados; verificar en la demo |
| Observabilidad | Métricas/dependencias/alertas | Dashboard, trazas y RUM (ADR-0034) |

## 6. ADR relacionados

- [ADR-0020](adr/ADR-0020-despliegue-en-railway-vercel-y-supabase.md): despliegue Railway/Vercel/Supabase.
- [ADR-0025](adr/ADR-0025-monolito-modular-por-capacidad.md): monolito modular.
- [ADR-0030](adr/ADR-0030-rabbitmq-como-mecanismo-asincrono-del-outbox.md): RabbitMQ/consumidor.
- [ADR-0031](adr/ADR-0031-api-gateway-kong-oss.md): Kong (enmendado el 2026-12-09: API Management con Kong Konnect).
- [ADR-0028](adr/ADR-0028-adjuntos-almacenamiento-externo-privado.md): storage externo privado.
- [ADR-0034](adr/ADR-0034-observabilidad-y-alertas.md): observabilidad/alertas (propuesta).

## 7. Cómo verificar

```bash
curl -s https://g3-chatbot-backend.up.railway.app/health
curl -s https://g3-chatbot-backend.up.railway.app/health/ready
curl -s https://g3-chatbot-backend.up.railway.app/openapi.json | jq '.paths | length'
curl -sI https://g3-chatbot-gateway-production.up.railway.app/health | grep -i kong
```

## 8. Limitaciones

- El C4 histórico [`c4.md`](c4.md) aún muestra Frontend → Backend directo y notas de “se actualizará”; esta vista es la referencia para el Hito 6.
- No se verificaron paneles de Railway/Vercel/Supabase ni el estado interno del consumidor.
- La observabilidad es una propuesta; no hay métricas/alertas implementadas.
