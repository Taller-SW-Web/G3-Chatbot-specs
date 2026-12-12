# Diseño: Checkout y simulación de pago con tarjeta

> Origen: SPEC-14 · Especificación de comportamiento: [`spec.md`](spec.md)

## Integraciones

| Módulo | Endpoint | Estado |
|---|---|---|
| Ventas | Creación del pedido y notificación del pago: ver SPEC-15 (la respuesta `nuevoEstado` decide la confirmación) | ✅ A8 |
| Ventas | Anulación por pago no completado: ver SPEC-15 | ✅ A9 |
| Seguridad | `POST /auth/introspeccion` (scope `tokens:introspeccion` **concedido**; credenciales reales desde Hito 4) | ✅ A3 |
| Productos, Despacho | Revalidación: disponibilidad, precios, evaluación, cupón y cotización | 🟡 A5 |

## Frontend

| Componente | Responsabilidad |
|---|---|
| `CheckoutPage` (pantalla completa) | Líneas, importes, cupón aplicado en solo lectura (`CheckoutCouponSummary`, SPEC-13) con "Cambiar" hacia `CartPage`, `AddressSection` (SPEC-12), "Editar carrito" y "Confirmar y pagar". |
| `CheckoutCouponSummary` (de SPEC-13) | Muestra código y descuento del cupón que trae el resumen del checkout; solo lectura y enlace "Cambiar" a `CartPage`. El checkout no aplica ni quita cupones. |
| `CheckoutDiffNotice` | Resalta los cambios de total cuando llega un `409`. |
| `PaymentForm` (sección "Método de pago" de `CheckoutPage`, solo tarjeta) | Campos de tarjeta con máscara, detección de marca, Luhn, vencimiento, CVV, aviso de simulación, temporizador de 15 min e intentos restantes. |
| `PaymentProcessing` | Estado "Procesando…" que bloquea la interfaz. |
| `OrderSuccessPage` (ruta `/exito?pedidoId=`) | Confirmación posterior al pago. Usa `ultimoPedido` si está en memoria; si no, recupera el pedido con `GET /api/v1/pedidos/{pedidoId}` (SPEC-17), valida la pertenencia y muestra el estado vacío ante un id ajeno o inexistente. "Ver estado del pedido" navega a `/pedido?pedidoId=`. La recarga no repite checkout ni pago (RN-CHK-19). |
| Seguridad del formulario | Los datos viven solo en el estado local del componente, se limpian al desmontar y no se guardan en el store ni en `sessionStorage`. |

## Backend

| Componente | Responsabilidad |
|---|---|
| `POST /api/v1/checkout` | Guardas de precondición, revalidación completa y creación del checkout; lo persiste en `PENDING_PAYMENT` antes de crear el pedido (SPEC-15). La llamada a Ventas tiene `CHECKOUT_SALES_DEADLINE_SECONDS` (30 s por defecto): si vence, responde `503 MODULO_NO_DISPONIBLE` recuperable con `checkoutId`, `orderId` provisional y `reintentable=true`; la misma `Idempotency-Key` reconcilia el pedido real. |
| `GET /api/v1/checkout/ultimo-documento` | Documento `{tipo, numero}` de la última compra completada del cliente autenticado (checkout en `PAYMENT_APPROVED` o `CONFIRMED`) para prellenar el checkout (RN-CHK-02). `404 SIN_COMPRA_COMPLETADA` si no hay ninguna; `401 REQUIERE_SESION` sin sesión; `Cache-Control: no-store` en `200` y `404`; el número no se registra en logs. Se declara antes de `GET /api/v1/checkout/{id}`. |
| `GET /api/v1/checkout/{id}` | Estado del checkout. |
| `POST /api/v1/checkout/{id}/pago` | Validación, simulación, registro del intento y disparo de la notificación. Un pago aprobado responde `estado: PAGO_EN_PROCESO` (con `nuevoEstado`, `motivo`, `reembolso` y `correoEnmascarado` en `null`) y deja el pedido en `PAYMENT_PENDING_NOTIFICATION`; el caso de uso ya no encola el correo de confirmación: lo hace el worker de outbox cuando Ventas responde `PAGADO` (SPEC-15, SPEC-16). |
| `CheckoutService` | Orquesta las precondiciones, la revalidación, la vigencia y los intentos. Persiste el checkout antes de Ventas, aplica el deadline, reconcilia por `Idempotency-Key` y bloquea el pago mientras el pedido sea provisional (`PEDIDO_EN_PROCESO`). |
| `IntrospeccionClient` | Llama a `POST /auth/introspeccion` con el token de servicio de `modulo-chatbot`; timeout de 3 s, sin caché (la sesión se valida en el momento exacto del pago). |
| `CardValidator` | Luhn, BIN, vencimiento y CVV. |
| `PaymentSimulator` (interfaz `PaymentGateway`) | Tabla de tarjetas de prueba; reemplazable por una pasarela real a futuro. |
| Job `ExpirarCheckouts` | Cada minuto; reconcilia el pedido pendiente con la misma `Idempotency-Key` antes de encolar la anulación con el `pedidoId` real. |
| Middleware de logging | Excluye el body de `/pago`. |
| Herramienta `iniciar_checkout` | Devuelve la acción `IR_A_CHECKOUT`; no crea el checkout, no cotiza, no pide dirección y **nunca paga**. |

## Desglose para issues

- [ ] `[BE]` Modelos `checkout` e `payment_attempt` con claves de idempotencia
- [ ] `[BE]` `CheckoutService`: guardas de precondición y revalidación completa
- [ ] `[BE]` `IntrospeccionClient` y el paso obligatorio de introspección antes del pago
- [ ] `[BE]` Endpoint `POST /checkout` (crea el checkout y llama a SPEC-15)
- [ ] `[BE]` `CardValidator` y `PaymentSimulator` con la tabla de tarjetas de prueba
- [ ] `[BE]` Endpoint `POST /checkout/{id}/pago` con límite de intentos
- [ ] `[BE]` Job de expiración y exclusión del body de pago en los logs
- [ ] `[BE]` Herramienta `iniciar_checkout`
- [ ] `[FE]` `CheckoutPage` (pantalla completa) y `CheckoutDiffNotice`
- [ ] `[FE]` `CheckoutCouponSummary` (cupón aplicado en solo lectura y "Cambiar" hacia `CartPage`)
- [ ] `[FE]` `PaymentForm` con máscaras, validación, temporizador e intentos
- [ ] `[FE]` `OrderSuccessPage` en `/exito?pedidoId=` con recuperación por `GET /api/v1/pedidos/{pedidoId}` al recargar
- [ ] `[QA]` Pruebas de todos los escenarios; prueba de que no hay PAN en la BD ni en los logs (grep sobre los logs de la prueba); E2E del pago aprobado y del rechazado 3 veces
