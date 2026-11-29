# Guion de demo — Hito 3 (retrospectivo y re-ejecutable)

> **Uso:** reconstruir la evidencia del Hito 3 con un recorrido corto (5–7 min) y capturar fecha, URLs y resultado.
> **Estado:** el demo original no está grabado; este guion sirve para re-ejecutarlo, no para afirmar que se ejecutó en octubre.
> **Precondición:** G6 operativo o fallback declarado; usuario de prueba con correo verificado.

## 1. Preparación (10 min antes)

- [ ] `GET /health` y `/health/ready` → 200.
- [ ] `GET /api/v1/catalogo/productos?pagina=1&tamanio=10` → 200 con productos.
- [ ] Frontend `https://g3-chatbot-frontend.vercel.app/` → 200.
- [ ] Usuario de prueba con sesión válida; carrito vacío.
- [ ] Si G6 no responde, activar el fallback acordado y avisarlo al inicio.

## 2. Recorrido (5–7 min)

1. **Home**: mostrar banner de ofertas, grid de productos y campo de chat.
2. **Chat**: escribir “busco zapatillas para correr de menos de 300 soles”; mostrar tool calling, carrusel y respuesta en streaming.
3. **Detalle**: abrir una tarjeta, elegir talla y agregar al carrito.
4. **Carrito**: mostrar líneas, subtotal y validación de stock.
5. **Registro/login** (si aplica): crear cuenta o iniciar sesión; mostrar verificación/MFA.
6. **Cierre**: explicar que el flujo completo de pago y pedido se demuestra en el Hito 4.

## 3. Evidencia a capturar

- Fecha/hora, commit desplegado y URL.
- Captura del carrusel y del carrito.
- Resultado de `GET /health`, `/health/ready` y catálogo.
- Si algo falla, capturar el `code`/`correlationId` y no ocultarlo.

## 4. Fallback

| Falla | Plan B |
|---|---|
| G6/catálogo | Usar `PRODUCTS_MODE=fake` en un entorno controlado o mostrar la grabación certificada; declarar que es fallback |
| LLM | Mostrar modo degradado y acciones rápidas |
| Auth/G7 | Usar usuario ya autenticado o modo fake local, declarándolo |

## 5. Cierre

“Este es el primer corte funcional: auth, chat, catálogo y carrito. La integración real con G5/G7 y el checkout completo se demuestran en los hitos siguientes.”
