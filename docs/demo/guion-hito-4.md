# Guion de demo — Hito 4 (retrospectivo y re-ejecutable)

> **Uso:** demostrar el flujo de checkout, pedido, postventa y seguridad (7–10 min).
> **Estado:** el demo original del 2026-11-07 usó Ventas/Despacho fake; la integración G5 real está certificada desde el 2026-11-28. Este guion re-ejecuta el flujo con el estado actual.
> **Precondición:** G6 operativo (o fallback), G5/G7 arriba, usuario de prueba y tarjeta de prueba.

## 1. Preparación

- [ ] `/health`, `/health/ready`, catálogo 200.
- [ ] G5/G7 responden (401 en health es esperado).
- [ ] Usuario con correo verificado y carrito vacío.
- [ ] Tarjeta de prueba `4111 1111 1111 1111`, `12/30`, CVV `123`.

## 2. Recorrido (7–10 min)

1. **Catálogo** → producto → talla → carrito.
2. **Carrito** → aplicar cupón (si hay) → ver total.
3. **Checkout** → dirección → cotización de envío → documento.
4. **Pago** → tarjeta de prueba → `APROBADO`.
5. **Pedido** → confirmación, `pedidoId`, estado `PAGADO`; explicar que el correo está en `fake` y declararlo.
6. **Postventa** → reclamo o devolución sobre un pedido `ENTREGADO`; mostrar `codigoSeguimiento` y estado.
7. **Seguridad** → abrir una ruta protegida sin sesión: el frontend redirige y la API responde 401; mostrar cabeceras `problem+json`.
8. **CI/CD** → mostrar el diagrama y un run verde; explicar gates (contract, integration, DAST, Trivy, Sonar).

## 3. Evidencia a capturar

- Fecha/hora, commit desplegado y URLs.
- `pedidoId`, `checkoutId`, `codigoSeguimiento` y estados.
- Captura de la confirmación y del reclamo/devolución.
- Si G5/G6 falla, capturar el `code`/`correlationId` y usar el fallback.

## 4. Fallback

| Falla | Plan B |
|---|---|
| G6 | Fallback de catálogo declarado o grabación certificada |
| G5 | Mostrar el acta G5 y una grabación; no inventar un pedido |
| Pago | Usar el simulador local; no hay cargo real |
| Correo | Declarar `EMAIL_MODE=fake`; mostrar el mensaje en memoria o el flujo de reenvío |

## 5. Cierre

“El flujo completo llega hasta pedido y postventa; las integraciones reales G5/G7 están certificadas. Los límites de la demo son correo fake, adjuntos locales y catálogo dependiente de G6.”
