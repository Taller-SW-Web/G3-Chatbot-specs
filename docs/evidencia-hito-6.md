# Evidencia del Hito 6 — Presentación final

> **Fecha de corte:** 2026-12-05 (UTC).
> **Commits de referencia:** specs `9d97d2d`, backend `e73ba39`, frontend `d979c6f`.
> **Regla:** este documento no maquilla el estado. Si un criterio no tiene evidencia verificable, se marca **No verificable** y se enlaza la issue o el documento que debe producirlo.
> **Actualización 2026-11-30:** la sección 7 (UI/UX) se refrescó con el frontend desplegado en `d979c6f` (fixes AA del PR #223) y la evidencia de #214. axe quedó en 0 critical / 0 serious con G6 caído.
> **Actualización 2026-12-09 (final):** UI/UX se re-capturó en producción con `89016a2` (#224 + #227). Los 4 flujos pasan, el descuento del carrito quedó en 5,14:1 y axe no reporta critical ni serious. UI/UX pasa a **Cumple**; límites en la sección 7.
> **Actualización 2026-12-05/06:** G6 volvió a responder (catálogo y promociones 200; `/health/dependencies` con G6 `up`); el APIM de G7 se configuró (#313 cerrada), el fix de cold starts (#317) está desplegado y la alerta #316 se cerró. La demo sigue sin ensayo/grabación.

## 1. Resumen

| Criterio | Peso | Estado | Evidencia |
|---|---:|---|---|
| Resumen funcional final | 10 % | Parcial | [`producto/resumen-funcional-final.md`](producto/resumen-funcional-final.md) |
| Arquitectura final | 10 % | Parcial | [`arquitectura/final.md`](arquitectura/final.md) + [`arquitectura/c4.md`](arquitectura/c4.md) |
| OWASP / seguridad (≥2) | 15 % | Parcial | [`seguridad/informe-pruebas-seguridad.md`](seguridad/informe-pruebas-seguridad.md): P1 #283/#284/#288 cerrados; ZAP pasivo e IDOR autenticado declarados como limitación |
| Demo funcional final | 25 % | No cumple | [`demo/guion-demo-final.md`](demo/guion-demo-final.md); G6 ya responde, pero falta ensayo/grabación y una cuenta de prueba verificada |
| Funcionalidades integradas | 15 % | Parcial | G5 certificado; G7 real; G6 operativo (catálogo 200); SMTP `fake`; adjuntos `supabase` |
| UI/UX mejorada | 10 % | Cumple | [`ux/evidencia-ui-ux.md`](ux/evidencia-ui-ux.md): capturas en producción (`c1e241f`/`89016a2`, 2026-12-06/09), 18 corridas axe con **0 critical / 0 serious** y descuento del carrito en 5,14:1. Límites: sesión para checkout/pedidos, lector real y 1.4.11/2.4.11 sin medir |
| Observabilidad y alertas | 10 % | Parcial | [`operacion/observabilidad-alertas.md`](operacion/observabilidad-alertas.md); `/metrics` interno, `/health/dependencies`, `verify-production` e issue `monitoreo-produccion` (abierta y cerrada con G6) |
| GitHub / integrantes | — | Cumple con reserva | [`evidencia-github-miembros.md`](evidencia-github-miembros.md) |

**Veredicto:** el Hito 6 **no está listo para presentarse**. G6 ya responde y el catálogo funciona; faltan la demo ensayada/grabada, una cuenta de prueba verificada y completar observabilidad.

## 2. Resumen funcional final

El Canal Chatbot es una aplicación mobile-first de compra asistida por IA para el Marketplace deportivo. Cubre el recorrido cliente: registro/login, descubrimiento, búsqueda conversacional, carrito, checkout, pago simulado, pedido, seguimiento, reclamos, devoluciones y retroalimentación.

- **24 capacidades** en `openspec/specs/`, **124 requisitos** y **467 escenarios**; validación `openspec validate --specs` 24/24.
- **8 módulos** backend y frontend: `mod-auth`, `mod-catalog`, `mod-cart`, `mod-shipping`, `mod-checkout`, `mod-orders`, `mod-postventa`, `mod-chat`.
- **Estado real de integraciones:** G7 Seguridad real; G5 Ventas/Postventa certificado; G2 Despacho por contrato; G6 Productos caído al corte; LLM real con fallback degradado; SMTP `fake`; adjuntos `local`.
- **URLs:** frontend `https://g3-chatbot-frontend.vercel.app`; backend `https://g3-chatbot-backend.up.railway.app`; gateway `https://g3-chatbot-gateway-production.up.railway.app`.
- **Límites declarados:** catálogo dependiente de G6; correo no enviado realmente; adjuntos en volumen efímero; CSP en `Report-Only`; #283/#284/#288 abiertas.

Ver [`producto/resumen-funcional-final.md`](producto/resumen-funcional-final.md).

## 3. Arquitectura final

La arquitectura vigente es un monolito modular por capacidad (ADR-0025) con arquitectura hexagonal dentro de cada módulo y estos contenedores:

- Frontend Next.js en Vercel, mismo origen vía proxy.
- Kong OSS DB-less en Railway delante del backend (ADR-0031).
- Backend FastAPI en Railway con `/api/v1`, SSE y OpenAPI.
- Worker/relay del outbox en el proceso de la API y consumidor separado en Railway (ADR-0030).
- PostgreSQL/Supabase; almacenamiento de adjuntos local en producción con excepción documentada.
- RabbitMQ/CloudAMQP para el flujo asíncrono.
- Observabilidad actual: health/ready, `X-Correlation-Id` y logs; sin métricas/dashboard/alertas.

Ver [`arquitectura/final.md`](arquitectura/final.md) y [`arquitectura/c4.md`](arquitectura/c4.md).

## 4. Seguridad y OWASP

Evidencias disponibles:

1. **DAST — OWASP ZAP**: job `DAST (OWASP ZAP)` del run [46191208312](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46191208312); artefacto `dast-zap-report`; 0 High, 0 Medium, 3 Low, 5 Info. Limitación: escaneo pasivo, no autentica ni prueba IDOR.
2. **SAST — CodeQL**: backend [46191208226](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46191208226), frontend [46139308477](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/actions/runs/46139308477); 0 alertas abiertas.
3. **SCA — Trivy + pip-audit + pnpm audit + Dependency Review**: jobs verdes en los runs anteriores; sin excepciones vigentes.
4. **Auth/IDOR**: `require_customer`, guards de pantalla, JWT/JWKS y 401 `problem+json`; pendiente prueba adversarial con dos clientes y cierre de #283/#284/#288.

Ver [`seguridad/informe-pruebas-seguridad.md`](seguridad/informe-pruebas-seguridad.md) para el mapeo OWASP y los riesgos residuales.

## 5. Demo final

El guion está en [`demo/guion-demo-final.md`](demo/guion-demo-final.md). Estado actual:

- Frontend 200; backend `/health` 200 y `/health/ready` 200; Kong 3.9.5.
- Catálogo **503/404** por G6; E2E real [46170508677](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/actions/runs/46170508677) con 2 fallos/1 pase.
- Chat anónimo responde; checkout/postventa requieren sesión y G5 real.
- Fallback documentado: si G6 no vuelve, usar `PRODUCTS_MODE=fake` en un entorno controlado o evidencia grabada, declarándolo en la demo.

**La demo no está ensayada al corte.** H6-Q1 debe ejecutarla con datos semilla y capturar evidencia.

## 6. Funcionalidades operativas e integradas

| Módulo | Estado | Evidencia / límite |
|---|---|---|
| G7 Seguridad | Real | Registro, verificación, login/MFA; issuer y scopes; ver [`evidencia-integracion-g7.md`](evidencia-integracion-g7.md) |
| G5 Ventas/Postventa | Real y certificado | `PED-2026-00095`, `REC-2026-0015`, `DEV-2026-0030`; ver [`evidencia-integracion-g5.md`](evidencia-integracion-g5.md) |
| G6 Productos | **Caído al corte** | Host responde “Azure Container App - Unavailable”; BFF 404/503; issue H6-00 |
| G2 Despacho | Contrato; no verificado en vivo | `tests/contract/`; `DISPATCH_MODE` documentado |
| SMTP | `fake` | `/health` `emailMode: fake`; no envía correo real |
| Adjuntos | `local` | Volumen efímero; excepción ADR-0028/runbook |

## 7. UI/UX

Evidencia al 2026-12-09 sobre el frontend desplegado en `c1e241f` (resto de pantallas) y `89016a2` (carrito, con #227), **con G6 operativo** ([`ux/evidencia-ui-ux.md`](ux/evidencia-ui-ux.md)):

- **Capturas:** 18 PNG en producción (Home con productos y 3 promociones, Chat con búsqueda real `adidas` y 10 tarjetas, Chat con error, Buscar vacío, Carrito con 1 ítem y descuento, Login, Registro, Checkout y Pedidos sin sesión) en 390×844 y 1440×900, más 1 de foco por teclado.
- **Los 4 flujos de #224 pasan:** indicadores del banner 24×24 con punto 8×8; “+” del carrusel visible y clicable a 1440; carrito anónimo con la línea y el subtotal tras recargar `/carrito`; búsqueda `[]` con estado vacío (sin spinner). Evidencia en [`ux/verificacion/flujos.json`](ux/verificacion/flujos.json).
- **axe (18 corridas):** **0 critical, 0 serious** y 10 moderate de `page-has-heading-one` (best-practice preexistente).
- **Contraste del descuento corregido en #227:** `#1e7e34` sobre blanco, 13 px = **5,14:1**; axe ya no reporta `color-contrast` en el carrito. Evidencia en [`ux/verificacion/carrito-89016a2.json`](ux/verificacion/carrito-89016a2.json).
- **Fixes AA previos siguen correctos:** error del chat 5,10:1, placeholder 5,39:1, `role="group"` en el feedback y `.tdot` sin animación con `prefers-reduced-motion`.
- **WCAG 2.2 AA verificado:** teclado, trampa de foco, `role="log"`/`role="status"`, reflow 320 px, 1.4.3, 2.5.8 y 4.1.2. Sin medir 1.4.11 y 2.4.11.
- **Límites:** Checkout/Pedidos requieren sesión; sin lector de pantalla real; el carrito tarda ~5–6 s en pintar la línea tras recargar; la búsqueda del bot responde a `adidas` pero no a “zapatillas”.
- **Rendimiento (corte previo):** LCP de carrito 4206 → 1758 ms; JS home 400,2 → 295,1 KB; TBT 783 → 109 ms.

## 8. Observabilidad y alertas

Estado actual (2026-12-09): `/health`, `/health/ready`, `X-Correlation-Id`, `/metrics` (interno; 403 directo), `/health/dependencies` por Kong y `verify-production`. `smoke`/`warmup` corren en modo monitor y abren/actualizan la issue `monitoreo-produccion`; #306 (G6) y #316 (cold starts de G7) se abrieron y cerraron con su fix.

Pendiente: dashboard, trazas, RUM, reglas A1/A2/A5/A6 y canal externo (Slack/correo). Evidencia de ejecución: `verify-production` [47625310216](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/47625310216) y smoke [47625415827](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/47625415827).

Ver [`operacion/observabilidad-alertas.md`](operacion/observabilidad-alertas.md).

## 9. GitHub e integrantes

Siete cuentas tienen commits en los tres repos: `Ankarmin` (David), `MathiasTL`, `SOoOnny` (Sonny), `SebJoq21` (Sebastian), `Lume03` (Alonso), `nikaaat` (Nikol) y `Diego-ArevaloM` (Diego). `development` es la rama por defecto; `main` es placeholder.

Ver [`evidencia-github-miembros.md`](evidencia-github-miembros.md).

## 10. Issues abiertas y dependencias

- **P0 demo:** catálogo/G6; #283 gateway; #284 devoluciones; #288 PII en logs.
- **P1 cierre:** #285 readiness; #286 idempotencia; #287 cookies; #289 uploads. (#209, #210 y #211 cerradas; #214 cerrada con el PR de specs #149 y su evidencia se refrescó con G6 operativo en el PR `Refs #214` de 2026-12-06.)
- **Documentación:** plan Hito 6, evidencia H1–H6, OWASP, observabilidad, guion, resumen final.
- **Dependencias:** #285 depende de #283; #286 depende de #284; la demo depende de G6 y #283/#284.

## 11. Limitaciones de esta evidencia

- No se accedió a paneles de Railway/Vercel/Supabase ni a Figma; el estado se infiere de HTTP, CI y docs.
- No se ejecutaron flujos autenticados, checkout ni devoluciones; no se leyeron `.env` ni secretos.
- Las comprobaciones de producción son de un instante; G6 puede recuperarse o volver a fallar.
- El backend local estaba dos commits detrás; se contrastó con `origin/development` y los runs.

## 12. Conclusión

El Hito 6 se puede cerrar, pero **no con el estado actual**. El orden es: contener G6, cerrar P1 de seguridad, actualizar evidencia/docs y ensayar la demo. Las issues de implementación deben crearse después de este documento y del plan [`odd/tasks/hito-6.md`](../odd/tasks/hito-6.md).
