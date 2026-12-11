# Diseño: Retroalimentación del cliente

> Origen: SPEC-24 · Especificación de comportamiento: [`spec.md`](spec.md) · Decisión: [ADR-0029](../../../docs/arquitectura/adr/ADR-0029-modelo-de-datos-de-retroalimentacion.md)
>
> **Alcance confirmado (2026-11-21, D5):** reacciones, sugerencias/bugs con adjunto, CSAT y notificación interna. Las tablas y la columna `order_ref.csat_sent` ya están definidas en `modelo-datos.md`; el código aún no está mergeado.
>
> **Ajuste de UX (2026-12-11, D6):** 👍 y 👎 solo en la última respuesta del asistente; las anteriores conservan "Copiar" y la reacción registrada como estado estático (issue #165).
>
> **Dueño canónico del CSAT (2026-11-26):** el backend y el contrato de `/pedidos/{pedidoId}/csat` son de `mod-postventa` (`csat_router.py`). La UI y el adapter del frontend también pasan a `mod-postventa`: el bloque se inyecta como slot desde `app/pedido/page.tsx` en el detalle del pedido. `mod-orders` conserva el detalle del pedido y el flag `csatEnviado`; no es dueño del adapter ni de la UI del CSAT.

## Integraciones

| Componente | Uso | Estado |
|---|---|---|
| Ventas, `POST /api/v2/csat` | Registrar la calificación de la compra | ✅ Publicado, `canal: "CHATBOT"` contemplado. Token del cliente, rol `CLIENTE`, sin scope (acuerdo A15) |
| `AttachmentStorage` (SPEC-23, reutilizado) | Guardar la captura de pantalla de un bug/sugerencia | ✅ Solo el puerto, ya existente; esta spec no crea un segundo mecanismo de carga ni usa la tabla `attachment` de SPEC-23 (la clave del objeto se guarda en `feedback_suggestion.screenshot_key`) |
| `EmailSender` / outbox (SPEC-16, reutilizado) | Notificación interna de sugerencias y bugs | ✅ Adaptador ya existente |
| "Mi cuenta" (SPEC-03 · Req. 7, archivado en `openspec/changes/archive/2026-11-21-alinear-specs-con-prototipo`) | Punto de entrada al formulario de sugerencia/bug | ✅ Implementado en frontend (botón "Enviar sugerencia / Reportar bug"); la pantalla ya está absorbida en `inicio-sesion` (archivo del 2026-11-21) |

## Frontend

| Componente | Responsabilidad |
|---|---|
| `MessageFeedback` (en `MessageRenderer`) | Fila de 👍, 👎 y "Copiar" debajo de la última respuesta del asistente; las respuestas anteriores muestran la reacción registrada como estado estático y solo "Copiar" (decisión D6). Estado optimista al tocar un ícono. |
| `useReaction` (hook) | Envía la reacción al backend, con reintento silencioso en segundo plano si falla. |
| `PurchaseRatingModal` | Popup "Califica tu compra" tras el pago: estrellas (1–5), comentario opcional, "Enviar calificación" (deshabilitado sin estrellas) y "Ahora no". Al guardar con éxito, el popup se reemplaza por "¡Gracias por tu calificación!". Se monta junto con `OrderConfirmation` (SPEC-15). Se guarda en el chatbot. "Ahora no" se recuerda por pedido en el navegador (LocalStorage, con `orderId` como clave): es por dispositivo por diseño y no se guarda en el backend, así que al borrar el almacenamiento o abrir otro dispositivo el popup puede volver a mostrarse. |
| `DeliveryRatingFooter` (en `mod-postventa`) | Bloque al pie del detalle de pedido (ruta `/pedido?pedidoId=<id>`), solo si el estado es `ENTREGADO` y no está calificado: "¿Qué tal fue tu pedido?", tres caritas (5, 3, 1) y "Enviar calificación" (deshabilitado sin carita). Se inyecta como slot desde `app/pedido/page.tsx`; `mod-orders` solo aporta el detalle del pedido y el flag `csatEnviado`. Se envía a Ventas; con `201`, el bloque se reemplaza por "¡Gracias por tu calificación!". No se monta en la lista de pedidos (`OrderHistoryPage`); `409 CSAT_ALREADY_SUBMITTED` se muestra como "Ya calificaste este pedido" y `422 ORDER_NOT_DELIVERED` como "Solo puedes calificar pedidos entregados". |
| Adapter de CSAT (en `mod-postventa`) | `calificarPedido(pedidoId, puntuacion, comentario?)` contra `POST /pedidos/{pedidoId}/csat`, sin `clienteId` en el cuerpo. `mod-orders` deja de declarar el endpoint y el adapter. |
| `FeedbackEntryPoint` (en `AccountPage` / "Mi cuenta") | Sección "Ayúdanos a mejorar" con el botón "Enviar sugerencia / Reportar bug". |
| `FeedbackForm` | Toggle Sugerencia/Bug, campo de título, descripción con contador (0/1000), correo prellenado desde el perfil, `AttachmentPicker` opcional (reutiliza el componente de selección de imagen de SPEC-23) y botones "Cancelar"/"Enviar". |
| Puerto `ChatbotApiPort` (ampliado) | `enviarReaccion`, `enviarCalificacion`, `enviarSugerencia`. |

## Backend

| Componente | Responsabilidad |
|---|---|
| `POST /api/v1/mensajes/{mensajeId}/reaccion` (`chatbot_router.py`) | Registra o actualiza la reacción (👍/👎) de un mensaje; sin autenticación obligatoria (usa `cliente_id` o `chat_sid`, igual que el resto del chat). |
| `POST /api/v1/pedidos/{pedidoId}/csat` (`mod_postventa`, `csat_router.py`) | Valida la pertenencia del pedido al cliente autenticado y que esté `ENTREGADO`, llama a `VentasClient.registrarCsat()` reenviando el token del cliente, normaliza el `403` de Ventas a `404 RECURSO_NO_ENCONTRADO` (anti-enumeración) y propaga `201`/`409`/`422`/`503`. El `clienteId` del cuerpo DEBE ser igual al `sub` del token. Marca `order_ref.csat_sent` solo si existe una fila de `order_ref` para el pedido. |
| `GET /api/v1/pedidos/{pedidoId}` (`mod_orders`) | Devuelve el detalle del pedido y expone `csatEnviado` (leído de `order_ref.csat_sent`) para que el slot de `mod-postventa` sepa si ya se calificó. No implementa ni declara el CSAT. |
| `POST /api/v1/pedidos/{pedidoId}/valoracion-compra` | Guarda la valoración de la experiencia de compra en `purchase_rating` (una por pedido). |
| `POST /api/v1/sugerencias` | Crea la sugerencia o el bug, sube la captura (si existe) vía `AttachmentStorage`, y encola la notificación interna por outbox. |
| `VentasClient.registrarCsat()` (`mod_postventa`) | Cliente de `POST /api/v2/csat`; reenvía el token del cliente (rol `CLIENTE`, sin scope; acuerdo A15), traduce el `403` de Ventas a `404 RECURSO_NO_ENCONTRADO` (anti-enumeración) y normaliza errores de Ventas (`codigo` → `code` interno). |
| `SugerenciaService` | Orquesta la validación, la subida opcional de la captura y el registro; aplica el límite de 5 por hora y, al superarlo, `POST /sugerencias` responde `429`. |
| `RateLimiter` (ampliado) | Agrega el límite de 30 reacciones/minuto y 5 sugerencias/hora por cliente o IP. |
| Tablas `message_reaction`, `feedback_suggestion` y `purchase_rating` | Ver más abajo. |

### Modelo de datos (resumen)

**`message_reaction`**: `id` (uuid, `uuidv7()`), `message_id` (FK → `message`, `ON DELETE CASCADE`), `customer_id` (uuid, nulo), `anonymous_sid` (text, nulo), `reaction` (`POSITIVE`/`NEGATIVE`), `created_at`, `updated_at`. `CHECK (customer_id IS NOT NULL OR anonymous_sid IS NOT NULL)` y `UNIQUE NULLS NOT DISTINCT (message_id, customer_id, anonymous_sid)`: una reacción vigente por mensaje y por quien reacciona (la columna nula no permite duplicados).

**`feedback_suggestion`**: `id`, `customer_id` (obligatorio, requiere sesión), `type` (`SUGGESTION`/`BUG`), `title` (≥ 3), `description` (6–1000), `contact_email`, `screenshot_key` (text, nulo: clave del objeto en el bucket privado, con la misma validación de tipo y tamaño de `AttachmentStorage`), `notification_status` (`PENDING`/`SENT`/`FAILED`, por defecto `PENDING`), `idempotency_key` (`UNIQUE`), `created_at`, `updated_at`.

**`purchase_rating`**: `id`, `order_id` (único; referencia al pedido del chatbot), `customer_id`, `rating` (`CHECK BETWEEN 1 AND 5`, estrellas), `comment` (nulo, máx. 500), `created_at`. Valoración de la experiencia de comprar en el chat; no se envía a Ventas.

**`order_ref.csat_sent`** (`boolean NOT NULL DEFAULT false`): marca que la calificación del pedido ya se envió a Ventas (o que Ventas respondió `409`), para no volver a mostrar el bloque sin preguntarle a Ventas en cada carga. Solo se actualiza cuando existe una fila de `order_ref` para el pedido (puede haberse creado en otro canal).

Pendiente hasta el Hito 5-6: el límite de frecuencia de las calificaciones (caritas de la entrega y estrellas de la compra). No se fija un valor por ahora; el `RateLimiter` solo aplica los límites vigentes de 30 reacciones por minuto y 5 sugerencias por hora.

`POST /sugerencias` responde `429` cuando el cliente supera las 5 sugerencias o bugs por hora; el frontend muestra "Ya enviaste varias sugerencias, intenta en un rato" (escenario "Exceso de sugerencias") y no se registra nada.

La calificación del pedido (CSAT) **no se guarda** como calificación propia: vive en Ventas (`POST /api/v2/csat`). La valoración de la compra sí es propia del chatbot (`purchase_rating`). ✅ Acuerdo A15 (Ventas, 12/10/2026): el endpoint se llama con el token del cliente (rol `CLIENTE`, sin scope); Ventas valida el `sub` del JWT contra el dueño del `pedidoId` y responde `403` si no coincide, y el BFF lo normaliza a `404 RECURSO_NO_ENCONTRADO` para no revelar si el pedido existe. El scope `postventa:csat:escribir` no existe.

### Contrato de los endpoints

| Método | Ruta | Éxito | Errores |
|---|---|---|---|
| POST | `/mensajes/{mensajeId}/reaccion` | `200 { mensajeId, reaccion }` (upsert por autor y mensaje) | `404 RECURSO_NO_ENCONTRADO` (mensaje de otra conversación), `429 DEMASIADAS_SOLICITUDES` (la UI lo ignora) |
| POST | `/pedidos/{pedidoId}/valoracion-compra` | `201 { valoracionId, estrellas }` | `400 VALIDACION`, `404 RECURSO_NO_ENCONTRADO`, `409 VALORACION_YA_REGISTRADA` |
| POST | `/pedidos/{pedidoId}/csat` | `201` (respuesta de Ventas) | `400 VALIDACION` (puntuación fuera de 1/3/5), `404 RECURSO_NO_ENCONTRADO`, `409 CSAT_ALREADY_SUBMITTED`, `422 ORDER_NOT_DELIVERED`, `503` |
| POST | `/sugerencias` | `201 { sugerenciaId, codigoSeguimiento }` | `400 VALIDACION`, `400 ADJUNTO_INVALIDO`, `429 DEMASIADAS_SOLICITUDES` |

- **Reacción:** cuerpo `{ "reaccion": "POSITIVE" | "NEGATIVE" }`. El upsert usa `(message_id, customer_id, anonymous_sid)`; cambiar de 👍 a 👎 actualiza la fila, no crea otra. "Copiar" no llama al backend.
- **Sugerencia:** `multipart/form-data` con `tipo`, `titulo`, `descripcion`, `correoContacto`, `captura?` y `Idempotency-Key`. Supuesto explícito: una sola llamada multipart; si el frontend hace carga previa, se cambia a `capturaId`. La captura se sube al bucket privado con `AttachmentStorage` y se guarda solo `feedback_suggestion.screenshot_key`; no usa la tabla `attachment`.
- **Valoración de compra:** `{ "estrellas": 1..5, "comentario?": "..." }`; una fila por `order_id` (`UNIQUE`). Un segundo envío responde `409 VALORACION_YA_REGISTRADA`.
- **CSAT:** se reenvía a Ventas; el chatbot no guarda una calificación propia. El cuerpo del frontend es `{ puntuacion, comentario? }` y no incluye `clienteId`; el backend lo arma con el `sub` del token. `order_ref.csat_sent` se marca con `201` o `409 CSAT_ALREADY_SUBMITTED` cuando existe la fila; si el pedido viene de otro canal, no hay fila y se responde igual. `409` se muestra como "Ya calificaste este pedido", `422 ORDER_NOT_DELIVERED` como "Solo puedes calificar pedidos entregados" y una `puntuacion` fuera de 1/3/5 responde `400 VALIDACION` antes de llamar a Ventas. Si el pedido no es del cliente (Ventas responde `403`) o no existe, el BFF responde `404 RECURSO_NO_ENCONTRADO` para no revelar su existencia, igual que `GET /pedidos/{pedidoId}` (`SPEC-17` · Requisito 1); la UI muestra el error genérico "No pudimos enviar tu calificación, intenta de nuevo" y conserva el bloque.
- **Notificación interna:** no tiene endpoint propio; el worker de outbox procesa `SEND_EMAIL` y actualiza `feedback_suggestion.notification_status` (`PENDING` → `SENT`/`FAILED`). Un fallo no se muestra al cliente.

### Encaje en los casos de uso del núcleo

Se agrega un caso de uso ligero, `GestionarRetroalimentacionUseCase` (sin dependencias externas salvo Ventas para el CSAT), separado de `GestionarConversacionUseCase` para no sobrecargarlo con una responsabilidad que no es de mensajería.

## Desglose para issues

- [ ] `[BE]` Tablas `message_reaction`, `feedback_suggestion` y `purchase_rating`, columna `order_ref.csat_sent`, migración Alembic
- [ ] `[BE]` Endpoint `POST /mensajes/{id}/reaccion` con upsert por `(message_id, cliente_id|chat_sid)`
- [ ] `[BE]` `VentasClient.registrarCsat()` y endpoint `POST /pedidos/{id}/csat` en `mod_postventa` (solo `ENTREGADO`, 1/3/5), con normalización de errores y `order_ref.csat_sent`
- [ ] `[BE]` Endpoint `POST /pedidos/{id}/valoracion-compra` y `purchase_rating`
- [ ] `[BE]` `SugerenciaService`: validación, subida de captura vía `AttachmentStorage`, registro
- [ ] `[BE]` Notificación interna por correo (outbox, reutilizando `EmailSender` de SPEC-16)
- [ ] `[BE]` `RateLimiter`: 30 reacciones/min, 5 sugerencias/hora
- [ ] `[FE]` `MessageFeedback` (solo en la última respuesta) y `useReaction` con estado optimista
- [ ] `[FE]` `PurchaseRatingModal` tras la confirmación del pedido y `DeliveryRatingFooter` en `mod-postventa`, inyectado como slot desde `app/pedido/page.tsx` en el detalle de un pedido `ENTREGADO` (no en la lista), con los textos de `409`/`422` y sin `clienteId` en el cuerpo
- [ ] `[FE]` `FeedbackEntryPoint` en "Mi cuenta" y `FeedbackForm` completo
- [x] `[INT]` Dar seguimiento al issue abierto en `G5-Ventas-Postventas` sobre la autenticación de `POST /api/v2/csat` (pregunta abierta 1 de la spec; resuelta en el acuerdo A15)
- [x] `[INT]` Actualizar `SPEC-16` para quitar la exclusión del CSAT de su "Fuera de alcance"
- [x] `[INT]` Marcar la pregunta abierta 9 de `docs/conversacion/README.md` como resuelta, enlazando a esta spec
- [ ] `[QA]` Pruebas de todos los escenarios, incluida la idempotencia de la calificación (`409` de Ventas) y el límite de sugerencias por hora
- [ ] `[QA]` Prueba de que una captura de bug nunca llega al LLM ni a una URL pública
