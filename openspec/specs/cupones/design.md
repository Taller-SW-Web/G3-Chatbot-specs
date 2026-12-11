# Diseño: Cupones de descuento

> Origen: SPEC-13 · Especificación de comportamiento: [`spec.md`](spec.md)

## Integraciones

| Módulo | Endpoint | Estado |
|---|---|---|
| Productos | `POST /cupones/validar {coupon_code, customer_ref, channel_id, lines[{sku, quantity, product_id?}]}` → `{ valid, code, rejection_reason, benefit{promotion_id}, discount_amount, result_amount, currency }`; `code` ∈ `CUPON_NO_ENCONTRADO, CUPON_INACTIVO, CUPON_FUERA_DE_VIGENCIA, MONTO_MINIMO_NO_ALCANZADO, CUPON_AGOTADO, LIMITE_CUPON_CLIENTE_ALCANZADO, CUSTOMER_REF_REQUERIDO, CUPON_NO_COMBINABLE` | 🟡 A5 · scope `cupones:validar` pendiente |
| Productos | `POST /promociones/evaluar` con `coupon_code` y `customer_ref` (totales combinados) | 🟡 A5 · scope `promociones:evaluar` pendiente |
| Ventas | Campo `cupon` en `POST /pedidos` | ✅ A8 |

🧩 El `code` de la respuesta de validación de cupones no es el `code` del chatbot; es el motivo tipificado del rechazo (`CodigoRechazoCupon`), y hay que distinguirlo del `code` HTTP genérico del canal.

## Frontend

| Componente | Responsabilidad |
|---|---|
| `CouponInput` (dentro de `CartBlock`) | Campo y botón "Aplicar"; estados de carga, error con motivo y aplicado con "Quitar". |
| `CheckoutCouponSummary` (en `CheckoutPage`) | Muestra el cupón aplicado del resumen del checkout (código y descuento) en solo lectura, con el enlace "Cambiar" que navega a `CartPage`. No incluye campo ni botón "Aplicar" (decisión D1). |
| `CartDiscountLines` | Línea "Cupón X: -S/ Y". |
| Avisos de retiro del cupón | Toast o mensaje en el chat. |

## Backend

| Componente | Responsabilidad |
|---|---|
| `POST/DELETE /api/v1/carrito/cupon` | Aplicar o quitar desde la UI. |
| `CuponService` | Normaliza, valida, guarda en el carrito, revalida y traduce el motivo. |
| `CuponesClient` | Cliente de Productos. |
| `RateLimiter` (cupones) | 5 fallos cada 10 min por cliente. |
| Herramientas `aplicar_cupon` y `quitar_cupon` | Uso desde el chat. |
| Integración con `TotalesCalculator` y `CheckoutService` | Revalidación en los cambios y antes de crear el pedido. |

## Desglose para issues

- [x] `[INT]` Acordar con Productos el endpoint real de validación de cupones y el catálogo de motivos (A5) — confirmado por Productos el 15/10 (A16)
- [ ] `[BE]` `CuponService`, `CuponesClient` y los endpoints aplicar/quitar
- [ ] `[BE]` Revalidación en `TotalesCalculator` y `CheckoutService`
- [ ] `[BE]` Rate limit de intentos y herramientas LLM
- [ ] `[FE]` `CouponInput` y los avisos de retiro
- [ ] `[FE]` `CheckoutCouponSummary` en `CheckoutPage` (solo lectura + "Cambiar" hacia `CartPage`)
- [ ] `[QA]` Pruebas de todos los escenarios y de cada motivo de rechazo
