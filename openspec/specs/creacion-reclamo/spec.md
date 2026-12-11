# Creación de reclamo

> Origen: SPEC-19 · Grupo: Postventa · Requiere sesión: Sí · Depende de: [`inicio-sesion`](../inicio-sesion/spec.md) (SPEC-03), [`motor-conversacion`](../motor-conversacion/spec.md) (SPEC-05), [`consulta-estado-pedido`](../consulta-estado-pedido/spec.md) (SPEC-17), Ventas (F6)

## Responsables

- **David:** `GestionarPostventa` (crear reclamo), `VentasClient` (reclamos), idempotencia y `ContactFormWidget`.
- **Alonso:** herramienta de reclamo con paso de confirmación.
- **Nikol (QA):** casos de prueba a partir de los escenarios, pruebas E2E si el flujo es crítico y validación contra la definición de terminado.

## Purpose

Permitir al cliente reportar un problema con un pedido desde el chat, de forma guiada y con una confirmación explícita, y entregarle un código para hacer seguimiento.

## Contexto

Ventas y Postventa gestiona los reclamos según el Libro de Reclamaciones (Indecopi). Su `api-contract.md` (v1.3.0) define F6 completo, incluidos el registro, la consulta y el listado, y confirma el **plazo de respuesta de 15 días hábiles**.

Distingue:

- **Reclamo:** disconformidad con el producto o servicio.
- **Queja:** malestar con la atención.

El reclamo requiere un bloque `consumidor` con nombre completo, **documento**, correo y teléfono — el mismo dato que SPEC-12 ya captura en el checkout, así que se reutiliza del último pedido del cliente en lugar de pedirlo de nuevo.

✅ **Resuelto (23/09):** Ventas agregó `GET /api/v2/reclamos/{codigoSeguimiento}` y el listado de reclamos (acuerdo A10), que desde el 12/10 el cliente consulta con `GET /api/v2/reclamos/me` y su propio token (A15). Ya se puede detectar duplicados contra el listado real, y SPEC-20 puede consultar el estado sin limitaciones.

## Alcance

Incluye:
- Detección de la intención de reclamar ("me llegó dañado", "quiero hacer un reclamo").
- Recolección guiada: pedido, tipo (`RECLAMO` o `QUEJA`), motivo tipificado, descripción y pedido concreto del cliente (qué solución espera).
- Reutilización del documento del cliente capturado en su último pedido (SPEC-12), sin volver a pedirlo si ya existe.
- Formulario de revisión prellenado y editable, con confirmación explícita.
- Registro en Ventas con idempotencia y constancia en el chat.
- Aviso si ya existe un reclamo abierto para el mismo pedido y motivo, consultando el listado real de Ventas.

### Fuera de alcance

- Adjuntar fotos o evidencias al reclamo (si se necesita evidencia, corresponde a una devolución, SPEC-21).
- Solicitud formal de devolución o cambio (F3 de Ventas): es SPEC-21.
- Respuesta o gestión del reclamo: la hace el equipo de Ventas mediante `PATCH /reclamos/{id}/respuesta`.

## Requirements

### Requirement: Acceso visible para crear un reclamo
El sistema DEBE (SHALL) ofrecer un acceso visible a "Crear reclamo" en la pestaña "Reclamos" de `OrderHistoryPage` (haya o no reclamos) y en el detalle de un pedido elegible. El acceso desde el chat ("quiero reclamar" o "Quiero hacer un reclamo") DEBE (SHALL) entrar al flujo de recolección guiada descrito abajo. La elegibilidad sigue las reglas existentes: todo reclamo se asocia a un pedido del cliente (RN-RCL-01) y el detalle solo ofrece "Crear reclamo" en pedidos con compra iniciada (cualquier estado salvo `CREADO`).

*Trazabilidad: SPEC-19 · Requisito 1; frontend #275 y #276 (issue #254).*

#### Scenario: Crear un reclamo desde la pestaña Reclamos
- **DADO** un cliente autenticado en la pestaña "Reclamos" de `OrderHistoryPage`, con o sin reclamos
- **CUANDO** la pestaña carga
- **ENTONCES** se muestra "Crear reclamo" arriba de la lista; al pulsarlo se abre una conversación nueva con el mensaje "Quiero hacer un reclamo" y el asistente sigue el escenario «Falta el pedido» del requisito «Recolección guiada» (pide el pedido y abre el formulario prellenado)

#### Scenario: Crear un reclamo desde el detalle de un pedido
- **DADO** el detalle de un pedido elegible del cliente (cualquier estado salvo `CREADO`)
- **CUANDO** el cliente pulsa "Crear reclamo"
- **ENTONCES** se abre `/reclamo?pedidoId=<id>` con el pedido ya identificado y el formulario de reclamo para completar

#### Scenario: Pedido sin compra iniciada
- **DADO** el detalle de un pedido `CREADO`
- **CUANDO** se muestra la pantalla
- **ENTONCES** el botón "Crear reclamo" no aparece

### Requirement: Recolección guiada
El sistema DEBE (SHALL) reunir los datos del reclamo conversando, sin enviarlo hasta la confirmación, y presentar un formulario de revisión prellenado.

Motivos: el formulario, la herramienta `preparar_reclamo` y el backend DEBEN (SHALL) aceptar únicamente los cinco motivos del contrato de G5: `INCUMPLIMIENTO_PLAZO_ENTREGA`, `PRODUCTO_DEFECTUOSO_O_INCORRECTO`, `COBRO_INDEBIDO_O_NO_RECONOCIDO`, `ATENCION_INADECUADA` e `INCUMPLIMIENTO_GARANTIA`. G5 no expone `OTRO` ni alias: el cliente DEBE (SHALL) elegir el motivo más cercano y explicar el caso concreto en `detalle` (mínimo 20 y máximo 1000 caracteres).

*Trazabilidad: SPEC-19 · Requisito 1. Alineado con el contrato real de G5 (2026-11).*

#### Scenario: Reclamo expresado en lenguaje natural
- **DADO** un cliente con el pedido PED-…891 `ENTREGADO`
- **CUANDO** escribe "las zapatillas que me llegaron tienen la suela despegada"
- **ENTONCES** el LLM invoca `preparar_reclamo {pedidoRef: "PED-…891", tipo: RECLAMO, motivo: PRODUCTO_DEFECTUOSO_O_INCORRECTO, descripcion: "..."}`, y el chat muestra el formulario prellenado con los campos editables, "¿Qué solución esperas?" y "Enviar reclamo"

#### Scenario: Falta el pedido
- **DADO** un cliente con varios pedidos
- **CUANDO** escribe "quiero reclamar"
- **ENTONCES** se muestra `OrderList` para elegir el pedido (el reclamo siempre se asocia a un pedido del cliente)

#### Scenario: Descripción insuficiente
- **DADO** una descripción de menos de 20 caracteres
- **CUANDO** se intenta enviar
- **ENTONCES** el formulario pide "Cuéntanos un poco más (mínimo 20 caracteres)"; el máximo es de 1000

#### Scenario: Caso que no encaja exactamente en un motivo
- **DADO** un caso que no corresponde exactamente a ninguno de los cinco motivos, por ejemplo "el producto dejó de funcionar y la tienda no aplica la garantía"
- **CUANDO** el cliente lo describe en el chat
- **ENTONCES** el formulario propone el motivo más cercano de la lista (en el ejemplo, `INCUMPLIMIENTO_GARANTIA`), lo deja editable y exige que el detalle explique el caso concreto; no se ofrece ni se envía `OTRO`

#### Scenario: Motivo fuera de la lista del contrato
- **DADO** un envío con un `motivo` que no está entre los cinco de G5, por ejemplo `OTRO` o un valor de una versión anterior como `PRODUCTO_DEFECTUOSO`
- **CUANDO** llega a `POST /api/v1/reclamos`
- **ENTONCES** responde `400 VALIDACION` con `errores[{campo: "motivo", mensaje}]`, no se llama a Ventas, no se crea el reclamo y el formulario solo ofrece los cinco motivos del contrato

### Requirement: Confirmación explícita y registro
El sistema DEBE (SHALL) registrar el reclamo en Ventas solo cuando el cliente pulsa "Enviar reclamo", con una `Idempotency-Key` (cabecera `Idempotency-Key`, igual que el resto de operaciones que crean algo), y mostrar la constancia.

Payload real `POST {VEN}/api/v2/reclamos`:
```json
{
  "pedidoId": "PED-2026-00891",
  "tipo": "RECLAMO",
  "canal": "CHATBOT",
  "motivo": "PRODUCTO_DEFECTUOSO_O_INCORRECTO",
  "detalle": "La suela de la zapatilla derecha se despegó al primer uso.",
  "consumidor": {
    "nombreCompleto": "Juan Pérez",
    "documento": "72458912",
    "email": "juan.perez@example.com",
    "telefono": "+51999888777"
  }
}
```

El cuerpo de `POST /api/v1/reclamos` es ese payload más `forzar` (booleano, por defecto `false`); `forzar` es una decisión del chatbot y no se reenvía a Ventas. El `motivo` enviado por el frontend DEBE (SHALL) ser uno de los cinco de G5; el backend NO DEBE (SHALL NOT) traducir alias ni aceptar valores de versiones anteriores.

*Trazabilidad: SPEC-19 · Requisito 2.*

#### Scenario: Reclamo registrado
- **DADO** un formulario confirmado, con el documento tomado del último pedido del cliente
- **CUANDO** Ventas responde `201 {reclamoId, codigoSeguimiento, estado: REGISTRADO, motivo, plazoDiasHabiles: 15, fechaLimiteSLA, respuestaVisibleCliente: null}`
- **ENTONCES** se guarda `claim_ref` y se muestra la constancia con el `codigoSeguimiento`, la fecha, el pedido, el motivo, "Recibirás respuesta antes del {fechaLimiteSLA}" y el texto "Guarda este código para consultar tu reclamo"

#### Scenario: Cliente sin documento registrado
- **DADO** un cliente cuyo único pedido previo no tiene documento guardado (caso raro, de datos migrados) o que nunca compró antes
- **CUANDO** intenta reclamar
- **ENTONCES** el formulario pide `tipoDocumento`/`numeroDocumento` en ese momento, con el mismo `DocumentoValidator` de SPEC-12

#### Scenario: Doble envío
- **DADO** dos envíos con la misma `Idempotency-Key`
- **CUANDO** se procesan
- **ENTONCES** se registra un solo reclamo y ambos reciben la misma constancia

#### Scenario: El cliente cancela
- **DADO** el formulario de reclamo abierto
- **CUANDO** el cliente pulsa "Cancelar" o escribe "mejor no"
- **ENTONCES** no se registra nada y el borrador se descarta

### Requirement: Reclamos duplicados
El sistema DEBE (SHALL) detectar, antes de registrar, si ya existe un reclamo abierto (no `ATENDIDO` ni `DERIVADO`) para el mismo pedido y motivo, consultando `GET /api/v1/reclamos` (proxy a `GET /api/v2/reclamos/me?estado=` con el token del cliente). La detección DEBE (SHALL) repetirse en el `POST /api/v1/reclamos` como comprobación autoritativa, no solo en la pantalla previa. Si existe un duplicado y el cliente no envía `forzar: true`, el backend responde `409 RECLAMO_DUPLICADO` con el `codigoSeguimiento` y el estado del reclamo existente; con `forzar: true` registra uno nuevo. La `Idempotency-Key` sigue aplicando en ambos casos.

*Trazabilidad: SPEC-19 · Requisito 3.*

#### Scenario: Reclamo abierto existente
- **DADO** un reclamo `REGISTRADO` o `EN_PROCESO` para PED-…891 con motivo `PRODUCTO_DEFECTUOSO_O_INCORRECTO`
- **CUANDO** el cliente intenta registrar otro igual sin `forzar`
- **ENTONCES** se informa el `codigoSeguimiento` existente y su estado, con "Ver estado" (SPEC-20), y no se crea uno nuevo; si confirma "Registrar uno nuevo de todas formas", el formulario reenvía con `forzar: true`

#### Scenario: Reclamo previo ya atendido
- **DADO** que el único reclamo previo sobre ese pedido y motivo está `ATENDIDO` o `DERIVADO`
- **CUANDO** el cliente registra uno nuevo
- **ENTONCES** se permite sin aviso (no es un duplicado, es un caso ya cerrado)

#### Scenario: Registro forzado
- **DADO** un reclamo abierto para el mismo pedido y motivo y una confirmación explícita del cliente
- **CUANDO** se envía `POST /api/v1/reclamos` con `forzar: true`
- **ENTONCES** se registra el nuevo reclamo, se guarda su `claim_ref` y se muestra una constancia nueva con su propio `codigoSeguimiento`

#### Scenario: Doble envío con `forzar`
- **DADO** dos envíos con la misma `Idempotency-Key` y `forzar: true`
- **CUANDO** se procesan
- **ENTONCES** se registra un solo reclamo y ambos reciben la misma constancia

#### Scenario: No se puede consultar el listado de duplicados
- **DADO** que `GET /api/v1/reclamos` falla o excede el tiempo de espera al comprobar duplicados
- **CUANDO** el cliente envía un reclamo distinto
- **ENTONCES** el registro continúa (decisión de falibilidad: el reclamo es la operación principal), se registra un aviso en los logs y el cliente no ve un error de duplicados; si el equipo prefiere bloquear, se cambia a `503 SERVICIO_NO_DISPONIBLE` en una decisión posterior

### Requirement: Tolerancia a fallos
El sistema DEBE (SHALL) informar con claridad si el reclamo no pudo registrarse, sin simular un registro.

*Trazabilidad: SPEC-19 · Requisito 4.*

#### Scenario: Ventas no disponible
- **DADO** que Ventas no responde al registrar
- **CUANDO** se envía
- **ENTONCES** se muestra "No pudimos registrar tu reclamo en este momento. Guardamos tu borrador por 24 horas" con "Reintentar", y el borrador queda en `conversation.context`

#### Scenario: Pedido no válido para reclamar
- **DADO** que Ventas rechaza con `400` (por ejemplo, datos incompletos)
- **CUANDO** se envía
- **ENTONCES** se muestra el mensaje de forma comprensible, mapeando `codigo` de Ventas a un `code` interno

#### Scenario: Duplicado detectado al registrar
- **DADO** un reclamo abierto para el mismo pedido y motivo, y un envío sin `forzar`
- **CUANDO** llega el `POST /api/v1/reclamos`
- **ENTONCES** se responde `409 RECLAMO_DUPLICADO` con `{ reclamoId, codigoSeguimiento, estado }`, no se llama a Ventas y el frontend muestra el aviso de duplicado con la opción de forzar

## Requisitos no funcionales

- **Confirmación:** ningún reclamo se registra solo por la decisión del LLM (SPEC-05 Req. 6).
- **Privacidad:** la descripción del cliente se envía tal cual a Ventas, y en los logs se registra truncada a 50 caracteres. El documento reutilizado del checkout nunca se muestra completo en el chat.
- **Normativa:** el plazo de respuesta es de **15 días hábiles**, confirmado por Ventas; se muestra la `fechaLimiteSLA` que ella misma calcula, sin que el chatbot la recalcule.
- **Rendimiento:** el registro tarda p95 ≤ 1 s; la consulta de duplicados antes de mostrar el formulario, p95 ≤ 500 ms.

## Criterio de completitud

La capacidad se considera correctamente implementada cuando:
- Todos los requisitos están implementados.
- Todos los escenarios definidos se cumplen.
- Los requisitos no funcionales aplicables se cumplen.
- No se han incorporado funcionalidades fuera del alcance.

## Decisiones

- **D4 — Duplicados de postventa (auditoría §4).** El chatbot detecta reclamos abiertos del mismo pedido y motivo contra el listado real de Ventas; si existe uno y el cliente no confirma, responde `409 RECLAMO_DUPLICADO` con el código y estado existentes. La confirmación explícita se expresa con `forzar: true` en `POST /api/v1/reclamos`. **Aprobada:** 2026-11-21. **Estado:** Implementado (2026-11-21); código mergeado en backend #141 (`b75fbea6`) y frontend #109 (`7432d463`). **Auditoría:** [auditoría de specs 2026-11](../../../docs/auditoria-specs-2026-11.md). **ADR:** [ADR-0027](../../../docs/arquitectura/adr/ADR-0027-duplicados-de-postventa-y-forzar.md).
- **D5 — Acceso visible para crear un reclamo (2026-12-11).** Se agrega "Crear reclamo" en la pestaña "Reclamos" (abre el chat con "Quiero hacer un reclamo") y en el detalle de un pedido elegible (navega a `/reclamo?pedidoId=<id>`; no aparece en `CREADO`). El chat sigue entrando por `preparar_reclamo` y el escenario «Falta el pedido», y la elegibilidad no cambia: todo reclamo se asocia a un pedido del cliente (RN-RCL-01). **Aprobada:** 2026-12-11. **Estado:** Implementado; frontend #275 (`mod-postventa`) y frontend #276 (`mod-orders`). **Issues:** [#254](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/issues/254).
