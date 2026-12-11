# Cupones de descuento

> Origen: SPEC-13 · Grupo: Checkout · Requiere sesión: Sí · Depende de: [`inicio-sesion`](../inicio-sesion/spec.md) (SPEC-03), [`gestion-carrito`](../gestion-carrito/spec.md) (SPEC-11), Productos (SPEC-005 y SPEC-006 de Productos), Ventas (F1)

## Responsables

- **David:** `CuponesClient`, aplicar y quitar cupón y recálculo del total.
- **Alonso:** herramientas `aplicar_cupon` y `quitar_cupon`.
- **Diego:** `CheckoutCouponSummary` (cupón aplicado en solo lectura) en `CheckoutPage`.
- **Nikol (QA):** casos de prueba a partir de los escenarios, pruebas E2E si el flujo es crítico y validación contra la definición de terminado.

## Purpose

Permitir al cliente aplicar un código de descuento a su carrito desde el chat y ver su efecto real en el total antes de pagar.

## Contexto

Productos y Ofertas gestiona cupones asociados a promociones de modalidad `CUPON`. Su SPEC-005 fija las reglas:

- Los canales **validan** un código por API **sin consumirlo**. La respuesta indica si es válido, el motivo de rechazo, el descuento y el importe resultante.
- El uso se **consume** cuando Ventas confirma el pedido tras el pago, y solo si el cupón forma parte del beneficio finalmente seleccionado.
- Si el cupón tiene límite por cliente, la validación exige un `customerRef`.
- La combinación con promociones automáticas y ofertas la resuelve el motor de Productos.

## Alcance

Incluye:
- Ingreso del código por texto ("tengo el cupón RUN10") o en el campo del carrito.
- Validación contra Productos con las líneas del carrito, el canal `CHATBOT` y el `customerRef` del cliente.
- Presentación del descuento o del motivo de rechazo.
- Un solo cupón por carrito; quitar o reemplazar el cupón.
- Revalidación del cupón al cambiar el carrito y al iniciar el checkout.
- Envío del código a Ventas en el snapshot del pedido, para su consumo al confirmar.

### Fuera de alcance

- Consumo del uso del cupón: lo hacen Ventas y Productos al confirmar el pedido.
- Varios cupones simultáneos.
- Generación o distribución de cupones.
- Aplicar, reemplazar o quitar cupones desde `CheckoutPage`: el checkout solo muestra el cupón
  aplicado en solo lectura, con el enlace "Cambiar" que vuelve al carrito (Requisito 6, decisión D1,
  issue #168).

## Requirements

### Requirement: Aplicar un cupón válido
El sistema DEBE (SHALL) validar el código con Productos (`POST /api/v1/cupones/validar` con `coupon_code`, `channel_id`, `lines` y `customer_ref`) y, si `valid = true`, guardarlo en el carrito y reflejar el descuento en los totales.

*Trazabilidad: SPEC-13 · Requisito 1.*

#### Scenario: Cupón válido por texto
- **DADO** un cliente autenticado con un carrito de S/ 300 elegible
- **CUANDO** escribe "aplica el cupón RUN10"
- **ENTONCES** se invoca `aplicar_cupon {codigo: "RUN10"}`, Productos responde `valid: true, discount_amount: 30.00` y el carrito muestra "Cupón RUN10: -S/ 30.00" con el total actualizado

#### Scenario: Código con espacios o minúsculas
- **DADO** el código " run10 "
- **CUANDO** se aplica
- **ENTONCES** se normaliza (trim y mayúsculas) antes de validar

#### Scenario: Reemplazar un cupón
- **DADO** un carrito con el cupón A
- **CUANDO** el cliente aplica el cupón B y este es válido
- **ENTONCES** se pregunta "¿Reemplazo el cupón A por B?" y, al confirmar, queda solo B

### Requirement: Rechazo con motivo claro
El sistema DEBE (SHALL) traducir el campo `code` de la respuesta de Productos (lista cerrada) a un mensaje comprensible, sin aplicar el cupón. El sistema NO DEBE (SHALL NOT) ramificar por `rejection_reason`, que es solo texto humano.

| `code` (Productos) | Mensaje |
|---|---|
| `CUPON_NO_ENCONTRADO` | "Ese cupón no existe. Revisa que esté bien escrito." |
| `CUPON_INACTIVO` / `CUPON_FUERA_DE_VIGENCIA` | "Ese cupón ya no está vigente." |
| `CUPON_AGOTADO` | "Ese cupón ya alcanzó su límite de usos." |
| `LIMITE_CUPON_CLIENTE_ALCANZADO` | "Ya usaste este cupón el máximo de veces permitido." |
| `MONTO_MINIMO_NO_ALCANZADO` | "Este cupón aplica para compras con un mínimo mayor al de tu carrito." |
| `CUSTOMER_REF_REQUERIDO` | "Inicia sesión para usar este cupón." |
| `CUPON_NO_COMBINABLE` | "Tu carrito ya tiene un beneficio mejor que no se combina con este cupón." |

*Trazabilidad: SPEC-13 · Requisito 2.*

#### Scenario: Monto mínimo no alcanzado
- **DADO** un cupón con monto mínimo no alcanzado por el carrito
- **CUANDO** se aplica
- **ENTONCES** Productos responde `valid: false, code: MONTO_MINIMO_NO_ALCANZADO`, el chatbot responde `422 CUPON_INVALIDO` y muestra el mensaje de la tabla con el botón "Ver productos" (el monto exacto del mínimo no viene en la respuesta)

#### Scenario: Cupón no combinable
- **DADO** que Productos responde `code: CUPON_NO_COMBINABLE`
- **CUANDO** se valida
- **ENTONCES** se informa que ya se aplica un beneficio mayor y el cupón no queda aplicado

#### Scenario: Cupón que exige cliente identificado
- **DADO** un cupón con límite por cliente y un `customer_ref` ausente
- **CUANDO** Productos responde `code: CUSTOMER_REF_REQUERIDO`
- **ENTONCES** se pide iniciar sesión y se conserva la acción pendiente (Requisito "Requiere sesión")

### Requirement: Requiere sesión
El sistema DEBE (SHALL) exigir la sesión para aplicar cupones y enviar `customer_ref` igual al `sub` del token del **cliente** (nunca el `sub` del token de servicio), porque Productos aplica límites por cliente.

*Trazabilidad: SPEC-13 · Requisito 3.*

#### Scenario: Visitante anónimo con cupón
- **DADO** un visitante sin sesión
- **CUANDO** intenta aplicar un cupón
- **ENTONCES** se pide iniciar sesión y se guarda `accionPendiente = APLICAR_CUPON{codigo}` para aplicarlo automáticamente después

#### Scenario: Cupón aplicado y cierre de sesión
- **DADO** un cliente con cupón que cierra sesión
- **CUANDO** el carrito vuelve a ser anónimo
- **ENTONCES** el cupón no se conserva en el carrito anónimo

### Requirement: Revalidación
El sistema DEBE (SHALL) revalidar el cupón cuando cambia el carrito y justo antes de crear el pedido, y retirarlo con aviso si `valid` pasó a `false`.

*Trazabilidad: SPEC-13 · Requisito 4.*

#### Scenario: Quitar productos invalida el cupón
- **DADO** un cupón con monto mínimo aplicado a un carrito que lo alcanzaba
- **CUANDO** el cliente quita productos y el carrito baja del mínimo
- **ENTONCES** el cupón se retira y se informa "Quitamos el cupón RUN10 porque tu compra ya no alcanza el mínimo"

#### Scenario: El cupón se agota antes de pagar
- **DADO** un cupón válido al aplicarlo
- **CUANDO** al iniciar el checkout Productos responde `code: CUPON_AGOTADO`
- **ENTONCES** el checkout se detiene con `409 CARRITO_DESACTUALIZADO`, el cupón se retira y se muestra el nuevo total antes de continuar

### Requirement: Protección contra fuerza bruta
El sistema DEBE (SHALL) limitar los intentos fallidos de cupones.

*Trazabilidad: SPEC-13 · Requisito 5.*

#### Scenario: Demasiados intentos inválidos
- **DADO** un cliente con 5 cupones inválidos en 10 minutos
- **CUANDO** intenta otro
- **ENTONCES** se responde `429` y el mensaje "Demasiados intentos, espera unos minutos"

#### Scenario: Contador tras un cupón válido
- **DADO** un cliente con 3 intentos inválidos
- **CUANDO** aplica un cupón válido
- **ENTONCES** el contador de intentos fallidos se reinicia

### Requirement: Cupón aplicado en el checkout (solo lectura)
El sistema DEBE (SHALL) mostrar en `CheckoutPage`, cuando el resumen del checkout tiene un cupón aplicado, el código y el descuento del cupón en solo lectura, con un enlace "Cambiar" que vuelve a `CartPage`. El sistema NO DEBE (SHALL NOT) ofrecer un campo para escribir un código, un botón "Aplicar" ni una acción para quitar el cupón desde `CheckoutPage`: los cupones se aplican, reemplazan o quitan solo en el carrito (SPEC-11) o por el chat.

*Trazabilidad: SPEC-13 · Requisito 6; SPEC-14 · Requisito 2. Decisión D1.*

#### Scenario: Cupón aplicado visible en el checkout
- **DADO** un resumen de checkout con el cupón RUN10 aplicado por S/ 30.00
- **CUANDO** se muestra `CheckoutPage`
- **ENTONCES** se muestra "Cupón RUN10: -S/ 30.00" en solo lectura, sin campo para escribir un código ni botón "Aplicar", y con el enlace "Cambiar"

#### Scenario: Cambiar el cupón desde el checkout
- **DADO** el enlace "Cambiar" del cupón en `CheckoutPage`
- **CUANDO** el cliente lo pulsa
- **ENTONCES** se navega a `CartPage` con el cupón vigente para quitarlo o reemplazarlo; ningún cupón se aplica, reemplaza ni quita desde `CheckoutPage`

#### Scenario: Checkout sin cupón
- **DADO** un resumen de checkout sin cupón aplicado
- **CUANDO** se muestra `CheckoutPage`
- **ENTONCES** no se muestra el bloque de cupón ni un campo para aplicarlo

## Requisitos no funcionales

- **Consistencia:** el chatbot no calcula el descuento del cupón; usa el que devuelve Productos. El total enviado a Ventas coincide con la última evaluación.
- **Idempotencia:** validar varias veces no consume usos (garantía de Productos); el chatbot nunca llama a una API de consumo.
- **Seguridad:** los códigos se registran en los logs parcialmente enmascarados (`RU***`).

## Criterio de completitud

La capacidad se considera correctamente implementada cuando:
- Todos los requisitos están implementados.
- Todos los escenarios definidos se cumplen.
- Los requisitos no funcionales aplicables se cumplen.
- No se han incorporado funcionalidades fuera del alcance.

## Decisiones

- **D1 — Cupón en el checkout en solo lectura (2026-12-11).** `CheckoutPage` muestra el cupón aplicado (código y descuento) cuando el resumen del checkout lo trae, con un enlace "Cambiar" que vuelve a `CartPage`; no hay campo ni acción para aplicar, reemplazar o quitar cupones en el checkout. Aplicar y cambiar sigue ocurriendo solo en el carrito o por el chat. **Aprobada:** 2026-12-11. **Issues:** #168.
