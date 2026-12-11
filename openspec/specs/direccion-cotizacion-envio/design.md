# Diseño: Dirección de entrega, documento del comprador y cotización de envío

> Origen: SPEC-12 · Especificación de comportamiento: [`spec.md`](spec.md) · Decisión: [D6](../../../docs/auditoria-specs-2026-11.md)

## Integraciones

| Módulo | Endpoint | Estado |
|---|---|---|
| Seguridad | `GET /usuarios/{id}/direcciones` (para prellenar, token del titular) | ✅ |
| Seguridad | `POST /usuarios/{id}/direcciones` (guardado opcional) | ✅ |
| Despacho | `POST /api/v1/cotizaciones` con `Authorization: Bearer <service-token>`, scope `cotizaciones:calcular`, audience `api-despacho` | ✅ contrato y scope concedido a `modulo-chatbot` (Seguridad #31) · credenciales reales en Hito 4 |
| Productos | `POST /productos/datos-fisicos/consulta` (lo usa Despacho, no el chatbot) | 🟡 no consume el canal |
| Ventas | Nombres de campo de `contacto` y `envio` usados por esta spec | ✅ `api-contract.md` §1.1 |

## Frontend

| Componente | Responsabilidad |
|---|---|
| `BuyerDocumentSection` (dentro de `CheckoutPage`) | Selector `tipoDocumento` (`DNI`, `RUC`, `CE`, `PASAPORTE`) y campo `numeroDocumento`; valida en vivo contra la expresión regular de cada tipo (Requisito 1) y muestra la regla esperada bajo el campo. |
| `AddressSection` (dentro de `CheckoutPage`) | Campos `destinatario`, `direccion` con selector de distrito embebido, `referencia` y el checkbox "Guardar esta dirección"; prellenado desde la dirección predeterminada si existe. |
| `ShippingQuote` | Costo, plazo y zona dentro de la misma pantalla; estado sin cobertura; reintentar. |

## Backend

| Componente | Responsabilidad |
|---|---|
| `GET /api/v1/direcciones` | Proxy a Seguridad con el token del cliente, usado solo para prellenar. |
| `POST /api/v1/envio/cotizar {destinatario, direccion, distrito, referencia?}` | Reúne `destino` y `lineas` desde el carrito, consulta a Despacho y guarda el snapshot en el checkout. |
| `GET /api/v1/checkout/ultimo-documento` | Solo del cliente autenticado (`require_customer`; `401 REQUIERE_SESION` sin sesión). Responde `200 {tipo, numero}` con el documento completo de su última compra completada (`summary.contacto` de un checkout en `PAYMENT_APPROVED` o `CONFIRMED`; `PENDING_PAYMENT`, `FAILED` y `EXPIRED` se ignoran) o `404 SIN_COMPRA_COMPLETADA` si no hay ninguna. Incluye `Cache-Control: no-store` en `200` y `404`; el número nunca se registra en logs. Se declara antes de `GET /api/v1/checkout/{id}` para que el segmento literal no se interprete como id. Solo prellena `BuyerDocumentSection`; `/sesion/perfil` sigue enmascarado. |
| `EnvioService` | Construye el payload real de Despacho a partir del carrito: `destino` + `lineas` con `sku` y `cantidad`; no calcula ni envía peso ni volumen. |
| `DespachoClient.cotizar()` | Timeout de 4 s; arma `POST /api/v1/cotizaciones` con los campos reales y normaliza los errores propios de Despacho. |
| `GuardarDireccionOpcional` | Se ejecuta junto a la creación del pedido (SPEC-15) solo si `guardarDireccion` es `true`; llama a Seguridad y, si falla, no bloquea el checkout: devuelve `avisoDireccion` con "No pudimos guardar tu dirección para la próxima vez". |
| `DocumentoValidator` | Aplica las expresiones regulares confirmadas por Ventas por `tipoDocumento` (incluida la validación del prefijo del RUC); responde `code: DATO_INVALIDO` si no cumple, igual que Ventas. No persiste el documento fuera del snapshot del pedido. |

🧩 El contrato real de Despacho ya no acepta `pesoKg` ni `volumenM3`; el canal solo manda `destino` y, si hay productos, `lineas` con `sku` + `cantidad`. El cálculo físico queda en Despacho / Productos, no en la capa del chatbot.

### Contrato del guardado opcional

- `POST /api/v1/checkout` recibe `guardarDireccion` (booleano, por defecto `false`) junto con `direccion` y `contacto`.
- Con `true`, `mod-checkout` invoca `GuardarDireccionOpcional`, que usa la superficie pública de `mod-shipping` y el token del cliente para llamar a `POST /usuarios/{id}/direcciones` de Seguridad con `{etiqueta?, departamento, provincia, distrito, direccion, referencia?, predeterminada?}`.
- El guardado ocurre antes o junto con la creación del pedido; no hay endpoint `/direcciones` de escritura expuesto por el chatbot en esta decisión.
- Si Seguridad responde error o timeout, el checkout continúa, el pedido se crea y la respuesta incluye `avisoDireccion`; no se revierte nada.
- Si `guardarDireccion` es `false`, no se llama a Seguridad y `avisoDireccion` es `null`.

### Mapeo de errores propios de Despacho

| Código de Despacho | Mapeo interno del chatbot |
|---|---|
| `DESP_ERROR_DESTINO_REQUERIDO` | `VALIDACION` / `destino requerido` |
| `DESP_ERROR_LINEAS_VACIAS` | `VALIDACION` / `lineas vacías` |
| `DESP_ERROR_CANTIDAD_INVALIDA` | `VALIDACION` / `cantidad inválida` |
| `DESP_ERROR_PRODUCTO_NO_ENCONTRADO` | `PRODUCTO_NO_DISPONIBLE` |
| `DESP_ERROR_DATOS_FISICOS_INCOMPLETOS` | `SERVICIO_NO_DISPONIBLE` o `VALIDACION` según el flujo |
| `DESP_ERROR_PRODUCTOS_NO_DISPONIBLE` | `SERVICIO_NO_DISPONIBLE` |
| `DESP_ERROR_LIMITE_COTIZACION` | `DEMASIADAS_SOLICITUDES` |

## Desglose para issues

- [ ] `[INT]` Obtener y configurar las credenciales reales de `modulo-chatbot` en Hito 4; el scope `cotizaciones:calcular` ya fue concedido (Seguridad #31)
- [ ] `[BE]` `DocumentoValidator` y el campo `BuyerDocumentSection` en el snapshot
- [ ] `[BE]` `EnvioService` y `DespachoClient` con el nuevo payload `destino + lineas` y el mapeo de errores
- [ ] `[BE]` Endpoint `envio/cotizar` con los nombres de campo alineados a Ventas
- [ ] `[BE]` `GuardarDireccionOpcional` integrado en la creación del pedido, con `guardarDireccion` y `avisoDireccion` no bloqueante
- [x] `[BE]` Endpoint `GET /api/v1/checkout/ultimo-documento` (última compra completada, solo del dueño, `no-store`)
- [ ] `[FE]` `BuyerDocumentSection` con prellenado del último documento usado desde `GET /api/v1/checkout/ultimo-documento`
- [ ] `[FE]` `AddressSection` (campos libres + selector de distrito + checkbox de guardado)
- [ ] `[FE]` `ShippingQuote` embebido en `CheckoutPage`
- [ ] `[QA]` Pruebas de todos los escenarios (documento, cobertura, sin cobertura, timeout, recotización y guardado fallido no bloqueante)
