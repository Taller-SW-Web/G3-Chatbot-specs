# Retroalimentación del cliente

> Origen: SPEC-24 · Grupo: Transversal · Requiere sesión: Parcial (ver Requisitos) · Depende de: [`motor-conversacion`](../motor-conversacion/spec.md) (SPEC-05), [`grabacion-pedido`](../grabacion-pedido/spec.md) (SPEC-15), [`notificacion-confirmacion`](../notificacion-confirmacion/spec.md) (SPEC-16), [`adjuntos-imagenes-chat`](../adjuntos-imagenes-chat/spec.md) (SPEC-23, solo el puerto `AttachmentStorage`; no su tabla `attachment`), el cambio `openspec/changes/alinear-specs-con-prototipo` (pantalla "Mi cuenta", implementada en frontend; su formalización en `inicio-sesion` sigue como cambio de spec aparte) · Se relaciona con: Ventas (F5 — CSAT)

## Responsables

- **Mathias:** backend — endpoints propios, integración con Ventas (CSAT), reutilización de `AttachmentStorage`.
- **Diego:** frontend — pulgares/copiar en el chat, modal de calificación, pantalla de sugerencias.
- **Nikol (QA):** casos de prueba a partir de los escenarios, verificación de que ninguno de los tres mecanismos bloquea el flujo principal si falla.

## Purpose

Darle al cliente tres formas distintas de opinar sobre su experiencia — una respuesta puntual del asistente, la compra que acaba de hacer, y la aplicación en general — sin interrumpir nunca el flujo principal de compra o conversación, y sin inventar almacenamiento propio donde ya existe un dueño (Ventas, para la satisfacción de la compra).

## Contexto

🧩 Esta spec se agrega a partir de tres mockups del equipo (02/10/2026) que unifican tres mecanismos de retroalimentación ya insinuados en otras partes del repo, pero nunca formalizados juntos:

1. **Reacciones rápidas (👍/👎) y copiar**, tras la última respuesta del asistente. Ya estaba *propuesto* en [`kpis.md` §3](../../../docs/conversacion/kpis.md#csat-propuesta-no-está-en-las-specs) y en la [pregunta abierta 9](../../../docs/conversacion/README.md#preguntas-abiertas) del repo, pero solo al final de una compra, reclamo o devolución, una vez por sesión. Esta spec **amplía** esa propuesta: al ser íconos persistentes y no un modal, se muestran bajo la última respuesta del asistente, no solo al cierre de una tarea (decisión D6). Con esto, la pregunta abierta 9 queda resuelta por esta spec.
2. **Calificación del pedido (caritas + comentario)**, al pie del detalle de un pedido `ENTREGADO`, más una **valoración de la experiencia de compra** (popup con estrellas, tras el pago, propia del chatbot). La calificación del pedido **es** la encuesta CSAT de Ventas (su F5), que `SPEC-16` había dejado fuera de alcance explícitamente ("Reembolsos: son responsabilidad de F4…" — en su redacción original, la encuesta CSAT no se mencionaba como parte del canal). Ventas ya publicó `POST /api/v2/csat` con `canal: "CHATBOT"` contemplado, así que esta spec la conecta ahí en vez de construir un almacenamiento propio. ✅ **Resuelto:** la sección "Fuera de alcance" de `SPEC-16` ya se actualizó para reflejar que el CSAT no está fuera de alcance.

   **Dueño canónico del CSAT:** el contrato y el backend viven en `mod-postventa` (`POST /pedidos/{pedidoId}/csat`, `csat_router.py`). La UI y el adapter del frontend también pasan a `mod-postventa`: el bloque de calificación se inyecta como slot desde `app/pedido/page.tsx` en el detalle del pedido. `mod-orders` deja de ser dueño del adapter y de la UI del CSAT; solo conserva el detalle del pedido y el flag `csatEnviado`.
3. **Sugerencia o reporte de bug**, desde la pantalla "Mi cuenta" (sección "Ayúdanos a mejorar"). No tiene dueño en ningún otro módulo — es retroalimentación sobre el canal mismo, no sobre un pedido. Se diseña como una capacidad propia del chatbot, reutilizando el puerto `AttachmentStorage` que ya existe (SPEC-23) para la captura de pantalla opcional, en vez de construir un segundo mecanismo de carga de archivos.

✅ Los mockups usan dos nombres porque son dos cosas distintas, no una inconsistencia: **INKA** es la tienda (la marca que ve el cliente en el encabezado), y **Botleta** es el propio asistente conversacional, ya nombrado y aprobado en [`persona-tono.md`](../../../docs/conversacion/persona-tono.md) ("Botleta: bot + atleta"). Por eso el modal de calificación habla en la voz de Botleta ("Tu opinión ayuda a Botleta a mejorar") mientras el encabezado de la app sigue mostrando INKA.

La pantalla "Mi cuenta" desde la que se accede a "Enviar sugerencia / Reportar bug" es parte de la spec base de `inicio-sesion` (Requisito 7, `AccountPage`, ruta `/cuenta`) desde el archivo del cambio `alinear-specs-con-prototipo` el 2026-11-21. Si cambia el nombre del componente o de la ruta, los Requisitos 4 y 5 de esta spec deben ajustarse.

## Alcance

Incluye:
- Reacciones 👍/👎 y "Copiar" en la última respuesta del asistente del chat; las respuestas anteriores
  conservan solo "Copiar" y su reacción registrada como estado estático.
- Calificación del pedido al pie del detalle de un pedido `ENTREGADO`: tres caritas (1, 3, 5) y comentario opcional, enviada a Ventas. No es un modal.
- Valoración de la experiencia de compra: popup "Califica tu compra" tras el pago, con estrellas (1 a 5) y comentario opcional, guardada en el chatbot (no va a Ventas).
- Entrada "Ayúdanos a mejorar" en la pantalla "Mi cuenta".
- Formulario "Enviar sugerencia / Reportar bug": tipo (Sugerencia o Bug), título, descripción, correo de contacto prellenado, captura de pantalla opcional.
- Notificación interna al equipo cuando se envía una sugerencia o un bug.
- Límites de uso y tolerancia a fallos de los tres mecanismos, sin bloquear nunca el flujo principal.

### Fuera de alcance

- Eliminación de una reacción ya enviada (cambiarla de 👍 a 👎 o al revés sí está incluido, solo en la
  última respuesta, ver Requisito 1), y edición o eliminación de una calificación ya enviada.
- Esta spec solo registra y notifica por correo (outbox); no hay bandeja ni interfaz de revisión dentro de la app. Cualquier seguimiento posterior con el cliente ocurre por correo, fuera del chat — tal como ya lo anticipa el texto de consentimiento del formulario.
- La calificación del pedido (CSAT) no tiene panel propio: vive en Ventas, fuera de este repo. La valoración de la experiencia de compra se guarda en `purchase_rating`, sin interfaz de revisión en la app.
- Pedir la calificación de forma proactiva cuando el pedido se entrega: el chatbot no recibe aviso de entrega; se ofrece solo cuando el cliente abre el pedido.
- Encuestas periódicas o proactivas (NPS, encuestas por correo fuera de una compra): no están en los mockups revisados.

## Requirements

### Requirement: Reacciones rápidas en la última respuesta
El sistema DEBE (SHALL) mostrar, debajo de la última respuesta del asistente (el mensaje completo del turno, con texto, carrusel o ambos), los controles 👍, 👎 y "Copiar", y DEBE (SHALL) registrar la reacción sin interrumpir la conversación. Las respuestas anteriores DEBEN (SHALL) mostrar solo "Copiar" como acción y, si tienen una reacción registrada, esa reacción se muestra como estado estático sin permitir cambiarla: 👍 y 👎 solo se ofrecen en la última respuesta.

*Trazabilidad: SPEC-24 · Requisito 1. Resuelve la pregunta abierta 9 de `docs/conversacion/README.md`, ampliándola a la última respuesta y no solo al cierre de una tarea. Decisión D6.*

#### Scenario: Reacción positiva
- **DADO** la última respuesta del asistente ya renderizada
- **CUANDO** el cliente toca 👍
- **ENTONCES** el ícono queda marcado como seleccionado, se registra la reacción ligada al `mensaje_id` y al `cliente_id` o `chat_sid`, y no se interrumpe la conversación

#### Scenario: Cambiar de reacción
- **DADO** la última respuesta marcada con 👍
- **CUANDO** el cliente toca 👎
- **ENTONCES** la reacción se actualiza a 👎 (no se acumulan ambas) y se registra el cambio

#### Scenario: Reacción en una respuesta anterior
- **DADO** una respuesta anterior con 👍 registrado y una respuesta nueva del asistente
- **CUANDO** el cliente mira la respuesta anterior
- **ENTONCES** la anterior muestra su 👍 como estado estático, sin permitir cambiarla, y solo ofrece "Copiar"; la respuesta nueva es la única que ofrece 👍 y 👎

#### Scenario: Copiar el texto de la respuesta
- **DADO** una respuesta con texto
- **CUANDO** el cliente toca "Copiar"
- **ENTONCES** el texto plano del bloque (sin los datos de las tarjetas estructuradas) se copia al portapapeles del dispositivo, y se confirma con un cambio breve del ícono; no se envía al backend ni se registra como reacción

#### Scenario: Registro falla
- **DADO** que el backend no responde al registrar una reacción en la última respuesta
- **CUANDO** el cliente toca 👍 o 👎
- **ENTONCES** el ícono se marca igual en el cliente (optimista) y el reintento del registro ocurre en segundo plano, sin mostrar error ni bloquear el chat

### Requirement: Acceso a retroalimentación desde "Mi cuenta"
El sistema DEBE (SHALL) mostrar en la pantalla "Mi cuenta" una sección "Ayúdanos a mejorar" con el botón "Enviar sugerencia / Reportar bug".

*Trazabilidad: SPEC-24 · Requisito 3. Depende de la pantalla "Mi cuenta" definida en `inicio-sesion` (SPEC-03 · Requisito 7, aplicada al archivar `alinear-specs-con-prototipo` el 2026-11-21).*

#### Scenario: Entrada visible para cualquier cliente autenticado
- **DADO** un cliente autenticado en "Mi cuenta"
- **CUANDO** la pantalla carga
- **ENTONCES** se muestra la sección "Ayúdanos a mejorar" con el botón, sin condición adicional (no depende de tener pedidos ni verificaciones previas)

### Requirement: Formulario de sugerencia o reporte de bug
El sistema DEBE (SHALL) permitir enviar una sugerencia o un reporte de error con tipo, título (mínimo 3 caracteres), descripción (mínimo 6, máximo 1000 caracteres), correo de contacto prellenado y editable, y una captura de pantalla opcional.

*Trazabilidad: SPEC-24 · Requisito 4.*

#### Scenario: Envío válido con captura
- **DADO** el formulario con tipo "Bug", título "No carga el carrito", descripción de 40 caracteres y una captura `.png` de 2 MB adjunta
- **CUANDO** el cliente pulsa "Enviar"
- **ENTONCES** la captura se sube primero mediante el mismo puerto `AttachmentStorage` de SPEC-23 (bucket privado, sin lectura pública), se registra la sugerencia con la clave de la captura (`screenshot_key`), y se muestra una confirmación con un código de seguimiento interno

#### Scenario: Campos obligatorios incompletos
- **DADO** un título de 2 caracteres o una descripción de 5 caracteres
- **CUANDO** el cliente intenta enviar
- **ENTONCES** el botón "Enviar" permanece deshabilitado y se muestra el texto de ayuda ("Completa el título (mín. 3) y la descripción (mín. 6) para activar Enviar"), igual que en el mockup

#### Scenario: Captura inválida
- **DADO** un archivo de más de 5 MB o que no es `image/jpeg` ni `image/png`
- **CUANDO** el cliente intenta adjuntarlo
- **ENTONCES** se rechaza en el cliente con un mensaje breve, sin impedir enviar el formulario sin captura

#### Scenario: Envío sin captura
- **DADO** un formulario válido sin ninguna imagen adjunta
- **CUANDO** el cliente pulsa "Enviar"
- **ENTONCES** se registra igual, sin clave de captura (`screenshot_key` nula)

#### Scenario: Backend no disponible al enviar
- **DADO** que el registro falla
- **CUANDO** el cliente pulsa "Enviar"
- **ENTONCES** se muestra "No pudimos enviar tu sugerencia, intenta de nuevo" y el formulario conserva lo escrito (salvo la captura, que debe adjuntarse de nuevo)

### Requirement: Notificación interna de sugerencias y bugs
El sistema DEBE (SHALL) notificar al equipo cuando se registra una sugerencia o un bug, reutilizando el mismo adaptador de correo de SPEC-16.

*Trazabilidad: SPEC-24 · Requisito 5.*

#### Scenario: Notificación enviada
- **DADO** una sugerencia o un bug recién registrado
- **CUANDO** se procesa el envío
- **ENTONCES** se encola un correo interno (dirección configurable) con el tipo, el título, la descripción, el correo de contacto del cliente y el enlace a la captura (si existe), usando el mismo `EmailSender`/outbox de SPEC-16

#### Scenario: Falla el envío del correo interno
- **DADO** que el correo interno falla
- **CUANDO** se reintenta (mismo mecanismo de outbox de SPEC-16)
- **ENTONCES** la sugerencia o el bug ya registrados no se pierden ni se marcan como fallidos frente al cliente; solo falla la notificación interna

### Requirement: Límites de uso de los tres mecanismos
El sistema DEBE (SHALL) limitar el envío de reacciones, calificaciones y sugerencias para evitar abuso, sin afectar el uso normal.

*Trazabilidad: SPEC-24 · Requisito 6.*

#### Scenario: Exceso de reacciones
- **DADO** un cliente o `chat_sid` que envía más de 30 reacciones en 1 minuto
- **CUANDO** intenta enviar otra
- **ENTONCES** se ignora en silencio (no se muestra error, es un límite anti-abuso, no una validación de negocio)

#### Scenario: Exceso de sugerencias
- **DADO** un cliente con 5 sugerencias o bugs enviados en 1 hora
- **CUANDO** intenta enviar otro
- **ENTONCES** se muestra "Ya enviaste varias sugerencias, intenta en un rato" y no se registra

### Requirement: Calificación de la entrega con caritas (CSAT, vía Ventas)
El sistema DEBE (SHALL) ofrecer la calificación del pedido (CSAT de Ventas) en un bloque fijo al pie del detalle de un pedido `ENTREGADO` (`OrderDetail`), nunca en la lista de pedidos ni en una ventana emergente, con tres caritas (feliz, neutral, triste) y un comentario opcional, y DEBE (SHALL) enviarla a Ventas (`POST /api/v2/csat`) en vez de almacenarla como calificación propia.

El contrato y la implementación del endpoint pertenecen a `mod-postventa`. En el frontend, el adapter y el bloque de calificación también pertenecen a `mod-postventa`: `app/pedido/page.tsx` compone el detalle de `mod-orders` e inyecta el bloque como slot; `mod-orders` solo expone el detalle del pedido y el flag `csatEnviado`.

El frontend NO DEBE (SHALL NOT) enviar `clienteId`: el backend lo arma con el `sub` del token del cliente. La interfaz DEBE (SHALL) mostrar `409 CSAT_ALREADY_SUBMITTED` como "Ya calificaste este pedido" (estado informativo, no error) y `422 ORDER_NOT_DELIVERED` como "Solo puedes calificar pedidos entregados".

Para un pedido ajeno o inexistente, el BFF DEBE (SHALL) responder `404 RECURSO_NO_ENCONTRADO` aunque Ventas devuelva `403`, para no revelar si el pedido existe (mismo patrón que `SPEC-17` · Requisito 1).

*Trazabilidad: SPEC-24 · Requisito 2. Ventas F5 — CSAT (`docs/contratos-integracion.md`); solo acepta pedidos `ENTREGADO`. Alineado con el contrato real de G5 (2026-11).*

#### Scenario: Calificación enviada
- **DADO** el detalle de un pedido `ENTREGADO` que el cliente no ha calificado
- **CUANDO** el cliente toca una carita y pulsa "Enviar calificación"
- **ENTONCES** el frontend llama a `POST /api/v1/pedidos/{pedidoId}/csat {puntuacion, comentario?}` sin `clienteId`, el backend arma `{pedidoId, clienteId, canal: "CHATBOT", puntuacion, comentario}` con el `clienteId` igual al `sub` del token del cliente y lo reenvía a Ventas con ese mismo token, `puntuacion` es 5 (feliz), 3 (neutral) o 1 (triste), Ventas responde `201`, y el bloque se reemplaza por el agradecimiento "¡Gracias por tu calificación!"

#### Scenario: Sin carita seleccionada
- **DADO** el bloque de calificación visible al pie del detalle del pedido
- **CUANDO** el cliente no ha tocado ninguna de las tres caritas
- **ENTONCES** el botón "Enviar calificación" permanece deshabilitado hasta que elija una carita

#### Scenario: Puntuación fuera de la escala acordada
- **DADO** el bloque de calificación visible en el detalle de un pedido
- **CUANDO** llega una petición con `puntuacion` distinta de 1, 3 o 5 (por ejemplo, 4)
- **ENTONCES** responde `400 VALIDACION` con `errores[{campo: "puntuacion", mensaje}]`, no se llama a Ventas y no se marca `order_ref.csat_sent`

#### Scenario: El cliente lo descarta
- **DADO** el bloque de calificación visible
- **CUANDO** el cliente no responde y sale de la pantalla
- **ENTONCES** no se envía nada, no se marca como calificado y el bloque vuelve a aparecer la próxima vez que abra ese pedido

#### Scenario: Encuesta ya registrada para ese pedido
- **DADO** que el cliente ya calificó ese pedido (por este canal o por otro)
- **CUANDO** Ventas responde `409 CSAT_ALREADY_SUBMITTED`
- **ENTONCES** el bloque se reemplaza por "Ya calificaste este pedido", sin mostrarlo como error, y se marca `order_ref.csat_sent`

#### Scenario: Ventas no disponible al calificar
- **DADO** que `POST /api/v2/csat` no responde
- **CUANDO** el cliente envía su calificación
- **ENTONCES** se informa "No pudimos enviar tu calificación, intenta de nuevo más tarde" y el bloque se conserva para reintentar; el detalle del pedido sigue usable

#### Scenario: El pedido no es del cliente
- **DADO** que el pedido no pertenece al cliente (Ventas responde `403`) o no existe
- **CUANDO** el cliente envía su calificación
- **ENTONCES** el BFF responde `404 RECURSO_NO_ENCONTRADO` sin revelar si el pedido existe, la UI muestra el error genérico "No pudimos enviar tu calificación, intenta de nuevo" y conserva el bloque

#### Scenario: Pedido no entregado según Ventas
- **DADO** que Ventas responde `422 ORDER_NOT_DELIVERED` al enviar la calificación
- **CUANDO** el cliente envía su calificación
- **ENTONCES** se muestra "Solo puedes calificar pedidos entregados" en el bloque, sin presentarlo como error de red, y se refresca el detalle para mostrar el estado vigente; si el estado ya no es `ENTREGADO`, el bloque deja de mostrarse

#### Scenario: Pedido aún no entregado
- **DADO** el detalle de un pedido en `CREADO`, `PAGADO`, `EN_PREPARACION` o `DESPACHADO`
- **CUANDO** se muestra la pantalla
- **ENTONCES** el bloque de calificación no aparece

#### Scenario: La lista de pedidos no muestra el bloque
- **DADO** la pantalla de historial de pedidos con uno o más pedidos `ENTREGADO`
- **CUANDO** se muestra la lista
- **ENTONCES** no aparece ninguna carita ni el botón "Enviar calificación"; el bloque solo se muestra al pie del detalle de cada pedido

#### Scenario: El `clienteId` no viaja desde el navegador
- **DADO** el bloque de calificación visible en el detalle de un pedido
- **CUANDO** el cliente envía su calificación
- **ENTONCES** el cuerpo enviado por el frontend contiene solo `puntuacion` y, si existe, `comentario`; el backend obtiene el `clienteId` del `sub` del token y no acepta un `clienteId` enviado por el cliente

### Requirement: Valoración de la experiencia de compra (propia del chatbot)
El sistema DEBE (SHALL) mostrar, después del pago y una vez confirmado el pedido, un popup "Califica tu compra" con estrellas (1 a 5) y comentario opcional, y DEBE (SHALL) guardar la valoración en el propio chatbot, sin enviarla a Ventas. No bloquea la confirmación del pedido.

*Trazabilidad: SPEC-24 · Requisito 7. Complementa el Requisito 2: esta valoración mide la experiencia de comprar en el chat; la del Requisito 2 mide el pedido recibido.*

#### Scenario: Valoración enviada
- **DADO** un pedido recién pagado y confirmado, con el popup abierto
- **CUANDO** el cliente toca una cantidad de estrellas y pulsa "Enviar calificación"
- **ENTONCES** se guarda `purchase_rating` con el pedido, el cliente, las estrellas (1 a 5) y el comentario, y el popup se reemplaza por el agradecimiento "¡Gracias por tu calificación!"

#### Scenario: Sin estrellas seleccionadas
- **DADO** el popup abierto
- **CUANDO** el cliente no ha tocado ninguna estrella
- **ENTONCES** el botón "Enviar calificación" permanece deshabilitado

#### Scenario: El cliente lo descarta
- **DADO** el popup abierto
- **CUANDO** el cliente toca "Ahora no"
- **ENTONCES** el popup se cierra sin guardar nada y no se vuelve a mostrar para ese mismo pedido en ese navegador. El descarte se recuerda por pedido en el navegador (LocalStorage, con `orderId` como clave), es por dispositivo por diseño y no se guarda en el backend; si se borra el almacenamiento o se abre en otro dispositivo, el popup puede volver a mostrarse

#### Scenario: Una sola valoración por pedido
- **DADO** un pedido con valoración de compra ya guardada
- **CUANDO** se vuelve a mostrar su confirmación
- **ENTONCES** el popup no aparece y no admite una segunda valoración

#### Scenario: Falla el guardado
- **DADO** que el backend no responde al guardar la valoración
- **CUANDO** el cliente pulsa "Enviar calificación"
- **ENTONCES** se muestra "No pudimos guardar tu opinión" y la confirmación del pedido sigue visible y sin cambios

## Contrato de endpoints

Los endpoints son propios del chatbot y viven en los módulos que indica `design.md`; el CSAT se reenvía a Ventas. El contrato de `/pedidos/{pedidoId}/csat` pertenece a `mod-postventa`; `mod-orders` no lo declara.

| Método | Ruta | Sesión | Cuerpo / respuesta | Errores propios |
|---|---|---|---|---|
| POST | `/mensajes/{mensajeId}/reaccion` | Opcional (`CLIENTE` o `chat_sid`) | `{ "reaccion": "POSITIVE" \| "NEGATIVE" }` → `200 { "mensajeId", "reaccion" }` (upsert) | `404 RECURSO_NO_ENCONTRADO`, `429 DEMASIADAS_SOLICITUDES` (la UI lo ignora en silencio) |
| POST | `/pedidos/{pedidoId}/valoracion-compra` | `CLIENTE` | `{ "estrellas": 1..5, "comentario?": "..." }` → `201 { "valoracionId", "estrellas" }` | `400 VALIDACION`, `404 RECURSO_NO_ENCONTRADO`, `409 VALORACION_YA_REGISTRADA` |
| POST | `/pedidos/{pedidoId}/csat` | `CLIENTE` | `{ "puntuacion": 5 \| 3 \| 1, "comentario?": "..." }` (sin `clienteId`; lo arma el backend con el `sub`) → `201` (proxy a Ventas) | `400 VALIDACION`, `404 RECURSO_NO_ENCONTRADO`, `409 CSAT_ALREADY_SUBMITTED`, `422 ORDER_NOT_DELIVERED`, `503` |
| POST | `/sugerencias` | `CLIENTE` | `multipart/form-data`: `tipo` (`SUGERENCIA`/`BUG`), `titulo`, `descripcion`, `correoContacto`, `captura?` (JPG/PNG ≤ 5 MB); `Idempotency-Key` obligatoria → `201 { "sugerenciaId", "codigoSeguimiento" }` | `400 VALIDACION`, `400 ADJUNTO_INVALIDO`, `429 DEMASIADAS_SOLICITUDES` |

**Supuesto explícito:** la captura de una sugerencia viaja en la misma llamada `multipart/form-data` para no añadir un endpoint de carga adicional. Si el frontend implementa una carga previa, el contrato pasa a `capturaId` y se actualiza en el mismo PR. La captura usa el puerto `AttachmentStorage` de SPEC-23, pero no la tabla `attachment`; se guarda en `feedback_suggestion.screenshot_key`.

## Requisitos no funcionales

- **Privacidad:** la captura de pantalla de un bug nunca se envía al LLM; vive en el mismo bucket privado que las imágenes del chat (SPEC-23), con el mismo tratamiento de URLs firmadas, nunca públicas. Se guarda como una clave de objeto propia de SPEC-24 (`feedback_suggestion.screenshot_key`), con la misma validación de tipo y tamaño del puerto; no usa la tabla `attachment`.
- **No bloqueante:** ninguno de los tres mecanismos puede impedir ni demorar el flujo principal (conversar, pagar, ver el pedido). Todos los fallos de registro se degradan en silencio o con un mensaje breve, nunca con un bloqueo.
- **Rendimiento:** registrar una reacción, p95 ≤ 400 ms; enviar la calificación a Ventas, p95 ≤ 1 s; registrar una sugerencia (sin captura), p95 ≤ 1 s.
- **Idempotencia:** el envío de la calificación del pedido usa `pedidoId` como clave natural (Ventas ya responde `409` ante duplicados); la valoración de la compra es única por pedido; el envío de una sugerencia usa una `Idempotency-Key` igual que el resto de operaciones que crean algo (ver convención general del repo).
- **Retención:** la captura de un bug sigue la misma política de retención que las imágenes del chat (SPEC-23 · pregunta abierta 2, todavía sin plazo fijado).

## Preguntas abiertas

1. ✅ **¿La calificación requiere un scope nuevo de Seguridad?** **Resuelta por Ventas (12/10/2026, acuerdo A15 en `docs/contratos-integracion.md`):** no requiere scope. `POST /api/v2/csat` se llama con el token del cliente (rol `CLIENTE`); Ventas valida el `sub` del JWT contra el dueño del `pedidoId` y responde `403` si no coincide. El scope `postventa:csat:escribir` no existe y no se solicita.

2. ✅ **¿`403` o `404` cuando un cliente intenta calificar un pedido ajeno?** **Resuelta (issue #84):** el BFF responde `404 RECURSO_NO_ENCONTRADO`, no `403`, para no revelar si el pedido existe. Ventas sigue devolviendo `403` cuando el `sub` no es el dueño, pero el chatbot lo normaliza a `404`, igual que hace `GET /pedidos/{pedidoId}` (`SPEC-17` · Requisito 1).

✅ **Resueltas con el equipo (02/10/2026):**
- INKA es la tienda y Botleta es el asistente: no hay conflicto de marca (ver "Contexto").
- ~~La calificación de compra es un modal que aparece después de pagar.~~ **Reemplazado (11/10/2026):** Ventas solo acepta calificar pedidos `ENTREGADO`, así que hay dos momentos: valoración de la compra (local, popup con estrellas) tras el pago, y calificación del pedido (Ventas, bloque al pie con caritas) en el detalle de un pedido entregado.
- La bandeja de sugerencias/bugs no tiene panel propio: solo se registra, y el seguimiento posterior con el cliente es por correo (ver "Fuera de alcance").
- Los pulgares 👍/👎 sí se muestran bajo la última respuesta del asistente, no solo al cierre de una tarea — se confirma el alcance ampliado respecto a la propuesta original de `kpis.md`; en las respuestas anteriores queda solo "Copiar" y la reacción registrada como estado estático (decisión D6). La pregunta abierta 9 de `docs/conversacion/README.md` queda completamente resuelta por esta spec.

## Criterio de completitud

- Todos los requisitos están implementados.
- Todos los escenarios definidos se cumplen.
- Los requisitos no funcionales aplicables se cumplen.
- `SPEC-16` fue actualizada para reflejar que el CSAT ya no está fuera de alcance.
- La pregunta abierta 9 de `docs/conversacion/README.md` queda marcada como resuelta, enlazando a esta spec.
- No se han incorporado funcionalidades fuera del alcance.

## Decisiones

- **D5 — Retroalimentación completa (auditoría §4).** Se implementan los cuatro mecanismos: reacciones 👍/👎 por mensaje, sugerencias y bugs con captura opcional y notificación interna, CSAT de la entrega reenviado a Ventas, y valoración de la experiencia de compra en `purchase_rating`. Las tablas `message_reaction`, `feedback_suggestion` y `purchase_rating` y la columna `order_ref.csat_sent` son las definidas en `modelo-datos.md`. **Aprobada:** 2026-11-21. **Estado:** Implementado (2026-11-21); código mergeado en backend #141 (`b75fbea6`) y frontend #109 (`7432d463`). **Auditoría:** [auditoría de specs 2026-11](../../../docs/auditoria-specs-2026-11.md). **ADR:** [ADR-0029](../../../docs/arquitectura/adr/ADR-0029-modelo-de-datos-de-retroalimentacion.md).
- **D6 — Reacciones solo en la última respuesta (2026-12-11).** Solo la última respuesta del asistente ofrece 👍/👎 y "Copiar"; las respuestas anteriores muestran únicamente "Copiar" y, si tienen una reacción registrada, la conservan como estado estático. Una reacción solo puede cambiarse en la última respuesta. **Aprobada:** 2026-12-11. **Issues:** #165.
