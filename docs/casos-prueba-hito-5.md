# Casos de prueba del Hito 5

> Tarea **H5-Q1** de [`odd/tasks/hito-5.md`](../odd/tasks/hito-5.md), issue [#60](https://github.com/Taller-SW-Web/G3-Chatbot-specs/issues/60).
> Fecha de corte: **2026-11-27**. Entorno de referencia: CI de `development` con módulos externos en `fake` (ADR-0022) y producción sobre `development`.
>
> **Actualización 2026-11-30:** H5-E1 está en **9/9** ([run 46166152507](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46166152507), backend #175/#258 cerradas); H5-P3 está **cerrada** ([run 46146016505](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46146016505), 2 VUs, 29,55 compras/s, 7 098 eventos); H5-F1 está **cerrada** (PR frontend [#198](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/pull/198) mergeado y P1 #182/#184/#186/#188/#189/#190 cerrados; los P2 #209/#210/#211 cerraron con #212/#213/#216). El DoD de §4 refleja ese estado y conserva el corte del 27/11 como histórico. Producción sigue **parcial**: catálogo 503 por G6 y E2E real 1/3. Ver [`evidencia-hito-5.md`](evidencia-hito-5.md) y [`estado-produccion.md`](operacion/estado-produccion.md).

Este documento no reescribe las specs: fija los casos operativos que se ejecutan o se justifican para cerrar el Hito 5. Cada caso tiene precondición, pasos, resultado esperado, tipo y evidencia. Los escenarios completos siguen viviendo en `openspec/specs/<capacidad>/spec.md`.

## 1. Resumen por flujo

| Flujo | Specs de referencia | Casos | Evidencia principal | Estado |
|---|---|---:|---|---|
| Catálogo y ofertas | `busqueda-filtrado`, `ofertas-promociones`, `tarjetas-detalle-producto` | 2 | `tests/unit/mod_catalog/*`, `tests/e2e/home.spec.ts`, `tests/e2e/offers-recommendations.fixture.spec.ts` | Ejecutado |
| Chat y adjuntos | `motor-conversacion`, `adjuntos-imagenes-chat` | 2 | `tests/unit/mod_chat/*`, `tests/e2e/chat.real.spec.ts`, `tests/e2e/smoke.spec.ts` | Ejecutado |
| Carrito y cupones | `gestion-carrito`, `cupones` | 2 | `tests/unit/mod_cart/*`, `tests/e2e/smoke.spec.ts` | Ejecutado |
| Checkout y pago | `checkout-pago`, `grabacion-pedido` | 2 | `tests/unit/mod_checkout/*`, `tests/integration/mod_checkout/*`, `tests/e2e/smoke.spec.ts` | Ejecutado |
| Pedidos y seguimiento | `consulta-estado-pedido`, `seguimiento-despacho`, `notificacion-confirmacion` | 2 | `tests/unit/mod_orders/*`, `tests/integration/mod_orders/*`, `tests/e2e/smoke.spec.ts` | Ejecutado |
| Postventa | `creacion-reclamo`, `solicitud-devolucion-cambio`, `consulta-reclamo`, `consulta-devolucion-reembolso` | 2 | `tests/unit/mod_postventa/*`, `tests/e2e/smoke.spec.ts` | Ejecutado |
| Cuenta y sesión | `inicio-sesion`, `registro-cliente`, `validacion-celular` | 2 | `tests/unit/mod_auth/*`, `tests/e2e/smoke.spec.ts` | Ejecutado |
| Administración | — | 1 | No hay backoffice en el canal; catálogo y pedidos se administran en G6/G5/G7 | Fuera de alcance justificado |

**Cobertura del criterio “todos los flujos tienen al menos un caso ejecutado o justificado”:** 7 flujos con evidencia en unitarias/E2E y 1 flujo (administración) justificado como fuera del alcance del canal.

## 2. Casos representativos

| ID | Flujo | Precondición | Pasos | Resultado esperado | Tipo | Evidencia |
|---|---|---|---|---|---|---|
| CP-H5-CAT-01 | Catálogo | Backend en `fake` con productos y ofertas | Abrir `/`; esperar la grilla; cambiar el orden; abrir el detalle de un producto | La grilla muestra tarjetas con precio/stock; el orden cambia; el detalle abre con el SKU correcto | E2E | [`home.spec.ts`](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/development/tests/e2e/home.spec.ts), [`homePage.test.tsx`](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/development/tests/unit/mod_catalog/homePage.test.tsx) |
| CP-H5-CAT-02 | Catálogo | Un SKU sin stock y otro con oferta vencida | Consultar el catálogo y el detalle | El agotado no permite agregar; el precio vencido se muestra como regular y no como oferta | Unidad/API | [`catalogo.test.ts`](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/development/tests/unit/mod_catalog/catalogo.test.ts), [`test_catalog_partial.py`](https://github.com/Taller-SW-Web/G3-Chatbot-backend/blob/development/tests/unit/mod_catalog/test_catalog_partial.py) |
| CP-H5-CHAT-01 | Chat | Sesión anónima con `chat_sid` | Crear conversación; enviar “Hola”; leer el stream SSE | Recibe `event: aceptado`, bloques de respuesta y `event: fin`; el historial persiste | API/E2E | [`test_send_message_sse.py`](https://github.com/Taller-SW-Web/G3-Chatbot-backend/blob/development/tests/unit/mod_chat/test_send_message_sse.py), [`chat.real.spec.ts`](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/development/tests/e2e/chat.real.spec.ts) |
| CP-H5-CHAT-02 | Chat/adjuntos | Sesión con una imagen JPG/PNG válida | Adjuntar imagen; enviar mensaje; consultar la URL firmada | La imagen se guarda privada; el mensaje referencia el adjunto; la URL firmada expira | API | [`test_attachment_service.py`](https://github.com/Taller-SW-Web/G3-Chatbot-backend/blob/development/tests/unit/mod_chat/test_attachment_service.py), [`chatPage-adjuntos.test.tsx`](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/development/tests/unit/mod_chat/chatPage-adjuntos.test.tsx) |
| CP-H5-CART-01 | Carrito | Catálogo con stock | Agregar un producto; cambiar cantidad; eliminar la línea | Totales recalculados; la línea desaparece al llegar a 0; no se permite superar stock | E2E/Unidad | [`smoke.spec.ts`](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/development/tests/e2e/smoke.spec.ts), [`cartPage.test.tsx`](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/development/tests/unit/mod_cart/cartPage.test.tsx) |
| CP-H5-CART-02 | Carrito/cupón | Un cupón válido y otro inválido | Aplicar cupón; recalcular; quitarlo | El válido descuenta; el inválido devuelve `CUPON_INVALIDO`; al quitarlo el total vuelve al subtotal | API/Unidad | [`test_coupon_use_case.py`](https://github.com/Taller-SW-Web/G3-Chatbot-backend/blob/development/tests/unit/mod_cart/test_coupon_use_case.py), [`cupon-adapter.test.ts`](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/development/tests/unit/mod_cart/cupon-adapter.test.ts) |
| CP-H5-CHK-01 | Checkout/pago | Cliente autenticado, carrito con stock y dirección válida | Confirmar checkout; pagar con la tarjeta de prueba aprobada | `201`/`200`; se crea el pedido en Ventas; el pago queda aprobado; el carrito se cierra | API/E2E | [`test_manage_checkout_use_case.py`](https://github.com/Taller-SW-Web/G3-Chatbot-backend/blob/development/tests/unit/mod_checkout/test_manage_checkout_use_case.py), [`test_cart_checkout_adapters_postgres.py`](https://github.com/Taller-SW-Web/G3-Chatbot-backend/blob/development/tests/integration/mod_checkout/test_cart_checkout_adapters_postgres.py) |
| CP-H5-CHK-02 | Checkout/pago | Pago rechazado o timeout de Ventas | Intentar pagar; reintentar con la misma `Idempotency-Key` | No se duplica el pedido; el rechazo se muestra sin perder el carrito; el reintento devuelve el mismo resultado | API | [`test_payment_concurrency_postgres.py`](https://github.com/Taller-SW-Web/G3-Chatbot-backend/blob/development/tests/integration/mod_checkout/test_payment_concurrency_postgres.py), [`test_checkout_sales_timeout.py`](https://github.com/Taller-SW-Web/G3-Chatbot-backend/blob/development/tests/unit/mod_checkout/test_checkout_sales_timeout.py) |
| CP-H5-ORD-01 | Pedidos | Pedido `ENTREGADO` con historial | Abrir `/pedido?pedidoId=…`; revisar historial y seguimiento | Se ven estado, hitos y datos de envío; no se exponen datos del repartidor ni GPS | Unidad/E2E | [`orderDetailPage.test.tsx`](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/development/tests/unit/mod_orders/orderDetailPage.test.tsx), [`seguimientoPage.test.tsx`](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/development/tests/unit/mod_orders/seguimientoPage.test.tsx) |
| CP-H5-ORD-02 | Pedidos | Pedido `PAGADO` y Despacho con 404 | Consultar seguimiento | Se devuelve el estado de Ventas con `detalleDisponible=false`, sin error visible | API | [`test_m5_order_tracking.py`](https://github.com/Taller-SW-Web/G3-Chatbot-backend/blob/development/tests/unit/mod_orders/test_m5_order_tracking.py) |
| CP-H5-POST-01 | Postventa | Pedido entregado dentro de plazo | Registrar reclamo/devolución con evidencia | `201` con código de seguimiento; el historial muestra la constancia | E2E/Unidad | [`reclamoPage.test.tsx`](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/development/tests/unit/mod_postventa/reclamoPage.test.tsx), [`devolucionPage.test.tsx`](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/development/tests/unit/mod_postventa/devolucionPage.test.tsx) |
| CP-H5-POST-02 | Postventa/CSAT | Pedido `ENTREGADO` sin calificar | Enviar CSAT con carita y comentario; reintentar | `201`; el bloque pasa a “Gracias”; un `409` se muestra como “Ya calificaste este pedido” | API/Unidad | [`test_csat_sent.py`](https://github.com/Taller-SW-Web/G3-Chatbot-backend/blob/development/tests/unit/mod_postventa/test_csat_sent.py), [`deliveryRating.test.tsx`](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/development/tests/unit/mod_postventa/deliveryRating.test.tsx) |
| CP-H5-AUTH-01 | Cuenta/sesión | Cliente sin sesión | Abrir login; ingresar credenciales válidas; recargar | La sesión persiste; las rutas privadas dejan de redirigir al login | E2E/Unidad | [`loginForm.test.tsx`](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/development/tests/unit/mod_auth/loginForm.test.tsx), [`smoke.spec.ts`](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/development/tests/e2e/smoke.spec.ts) |
| CP-H5-AUTH-02 | Cuenta/sesión | Registro con correo no verificado | Registrarse; reenviar verificación; iniciar sesión | El correo se envía una vez por intento; el login exige verificación; el reenvío respeta el límite | API/Unidad | [`test_session_router.py`](https://github.com/Taller-SW-Web/G3-Chatbot-backend/blob/development/tests/unit/mod_auth/test_session_router.py), [`registroForm.test.tsx`](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/development/tests/unit/mod_auth/registroForm.test.tsx) |
| CP-H5-ADM-01 | Administración | — | — | El canal no tiene backoffice propio: catálogo, pedidos, reclamos y devoluciones se administran en G6/G5/G7; dentro del canal, `/cuenta` cubre perfil y sesión | Justificado fuera de alcance | `docs/arquitectura/modularizacion.md` |

## 3. Evidencia de ejecución

| Evidencia | Enlace |
|---|---|
| CI backend `development` (unitarias, integración, gateway, DAST, Sonar) | [run 45932607534](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/45932607534) (corte 2026-11-27) |
| CI frontend `development` (unitarias, E2E, build, modules) | [run 45925602758](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/actions/runs/45925602758) (corte 2026-11-27) |
| CI specs `development` | [run 45918803842](https://github.com/Taller-SW-Web/G3-Chatbot-specs/actions/runs/45918803842) (corte 2026-11-27) |
| Evals del chatbot (H5-E1), vigente | [run 46166152507](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46166152507): 9/9, 0 skipped |
| Performance con broker y checkout paralelo (H5-P3/P5), vigente | [run 46146016505](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46146016505): 2 VUs, 29,55 compras/s, 7 098 eventos |
| Performance con broker, histórico 2026-11-26 | [run 45887721116](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/45887721116): 1 533 eventos, 12,77 compras/s en serie |
| Evidencia del flujo asíncrono (H5-M4) | [`evidencia-mecanismo-asincrono.md`](evidencia-mecanismo-asincrono.md) |

Los casos de tipo E2E se ejecutan en el job `e2e` del frontend con los módulos en `fake`; los de API, en `pytest`; los unitarios, en Vitest/pytest. Las pruebas con G5/G6/G7 reales se registran en `docs/contratos-integracion.md` y en las issues de integración.

## 4. Validación del DoD del Hito 5

| Tarea | Estado | Evidencia |
|---|---|---|
| H5-C1 | ✅ | `pip-audit` y `pnpm audit` bloqueantes; CI actual |
| H5-C2 | ✅ | DAST ZAP y gate de alertas High; backend #210 |
| H5-C3 | ⚪ | Abandonada por decisión del owner (Ankarmin, 2026-11-27); quedó sin implementar: frontend #139 se cerró como `NOT_PLANNED` al moverse a specs y specs #50 está cerrada. Hoy producción se despliega desde `development` por Vercel y Railway, sin deploy por Actions |
| H5-C4 | ✅ | CODEOWNERS y ruleset; ADR-0024/CI |
| H5-C5 | ✅ | Revisión de seguridad del pipeline; ADR-0024 |
| H5-I1 | ✅ | Pruebas de contrato G7/G6/G2/G5; job bloqueante `contract`; backend #174 cerrada, #226–#229, run 46050322098 |
| H5-I2 | ✅ | E2E sin `test.fixme`; CI frontend |
| H5-E1 | ✅ | Suite y workflow en `development` (backend #230); corrida vigente **9/9, 0 skipped** ([run 46166152507](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46166152507)); backend #175 y #258 cerradas. Histórico: 7/9 en [run 46073219673](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46073219673) |
| H5-I3 | ✅ | Este documento + [`evidencia-hito-5.md`](evidencia-hito-5.md); sincronizado con specs #117 y #141 |
| H5-P1/P2/P5 | ✅ | `docs/slo-performance.md`; corrida vigente [46146016505](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46146016505) (7 098 eventos); histórico 2026-11-26: run 45887721116 (1 533 eventos) |
| H5-P3 | ✅ | Checkout en paralelo con **2 VUs**: **29,55 compras/s** y 0 errores en [run 46146016505](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46146016505); backend #190 cerrada |
| H5-P4 | ✅ | Lighthouse CI en el gate `check`; frontend #180, #144 cerrada, run 46048924659 |
| H5-G1 | ✅ | ADR-0031; specs #81 |
| H5-G2 | ✅ | Backend #211 y frontend #152 mergeados; backend #178 y frontend #142 cerradas; gateway verificado en producción el 2026-11-27 ([`evidencia-hito-5.md` §8](evidencia-hito-5.md)) |
| H5-G3 | ✅ | Backend #214 mergeado; backend #179 cerrada |
| H5-M1/M2/M3 | ✅ | Código en `development`; consumidor desplegado; backend #177 cerrada |
| H5-M4 | ✅ | [`evidencia-mecanismo-asincrono.md`](evidencia-mecanismo-asincrono.md) |
| H5-F1 | ✅ | Informe [`evaluacion-integral-frontend.md`](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/development/docs/evaluacion-integral-frontend.md); consolidación 8/8 en PR [#198](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/pull/198) mergeado (`cad0d6e`); frontend #145 y P1 #182/#184/#186/#188/#189/#190 cerrados; P2 #209/#210/#211 cerrados con #212/#213/#216 |
| H5-X1 | 🟡 | Verificación de producción **parcial** al 2026-11-30: catálogo 503 por G6 y E2E real 1/3; guardia de gateway activa (403 directo). backend #183 cerró la verificación inicial; seguimiento en [`estado-produccion.md`](operacion/estado-produccion.md) y backend #306 |
| H5-Q1 | ✅ | Este documento |

## 5. Casos fallidos, limitaciones y seguimiento

- **Contratos G7/G6/G2/G5:** el job `contract` es bloqueante y está en verde (backend #174 cerrada; #226–#229).
- **Evals del chatbot:** cerradas con **9/9, 0 skipped** en la corrida [46166152507](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46166152507); backend #175 y #258 cerradas. La corrida 7/9 de 46073219673 queda como histórico.
- **Lighthouse:** cerrado con frontend #180 (job `lighthouse` en el gate `check`); la deuda de LCP/TBT en CI sigue en frontend #164.
- **Gateway Kong:** desplegado; guardia activa al 2026-11-30 (acceso directo 403 `GATEWAY_REQUIRED`, #283/#308 cerrados).
- **H5-C3 (deploy por Actions):** abandonada por decisión del owner (Ankarmin, 2026-11-27); quedó sin implementar: frontend #139 se cerró como `NOT_PLANNED` al moverse a specs y specs #50 está cerrada. Hoy producción se despliega desde `development` por Vercel y Railway.
- **Checkout en paralelo (H5-P3):** cerrado con 2 VUs y 29,55 compras/s ([run 46146016505](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46146016505)); backend #190 cerrada.
- **Evaluación integral del frontend (H5-F1):** cerrada; informe consolidado en el PR #198 mergeado y P1 #182/#184/#186/#188/#189/#190 corregidos. Los P2 #209/#210/#211 se cerraron con #212/#213/#216 (ver [`evidencia-hito-5.md` §4.1](evidencia-hito-5.md#41-evaluación-integral-del-frontend-h5-f1)).
- **Producción (H5-X1):** parcial al 2026-11-30: catálogo 503 por G6 (APIM `NXDOMAIN`/Container App detenida) y E2E real 1/3; alerta en backend #306. Ver [`estado-produccion.md`](operacion/estado-produccion.md).
- **Adjuntos:** producción usa `ATTACHMENT_STORAGE` en `supabase`/`local`; revisar volumen y bucket antes de la demo. El cierre operativo y el checklist están en el [runbook §13](operacion/adjuntos-supabase.md#13-estado-de-cierre-2026-11-27).
- **Administración:** el canal no tiene backoffice; se justifica fuera de alcance y se cubre en los módulos dueños.
- Los casos que dependen de G5/G6/G7 reales se ejecutan de forma manual/controlada; el CI usa fakes para no depender de servicios externos.

Cualquier caso que falle debe quedar enlazado a una issue concreta. Al 2026-11-30 el único pendiente funcional conocido es el catálogo real de producción por G6 (backend #306); el histórico de pendientes al 2026-11-27 se conserva arriba.
