# Wireframes del Hito 1 — inventario y estado

> **Estado:** los wireframes se diseñaron en Figma en septiembre de 2026. **No se conservan exports PNG/PDF en el repositorio** y el archivo de Figma requiere una cuenta del equipo para abrirse. Esta página deja el inventario de las 9 pantallas y declara la ausencia para que la evidencia sea honesta y verificable.

## Fuente

- Figma: [Chatbot — diseño](https://www.figma.com/design/RjFXUJR82LQ2vSd6UP2xEj/Chatbot?node-id=1116-2&p=f&t=o8r5m6UtTPqXuxOn-0) (requiere cuenta; enlace agregado el 2026-10-16).
- No hay carpeta `Mockups-Wireframes/app` en el repositorio. El design system vive en el código del frontend (`src/app/globals.css`, `src/app/layout.tsx`, `src/shared/ui/`) y se documenta en [`../design-system.md`](../design-system.md).

## Inventario de pantallas

| # | Pantalla | Objetivo | Nodo Figma | Export versionado | Autor | Fecha |
|---|---|---|---|---|---|---|
| 1 | Inicio | Entrada al canal y primera conversación | No documentado en el repo | ❌ No conservado | Equipo G3 | 2026-09 (Hito 1) |
| 2 | Sidebar | Historial y navegación entre conversaciones | No documentado en el repo | ❌ No conservado | Equipo G3 | 2026-09 (Hito 1) |
| 3 | Buscar chats | Encontrar una conversación anterior | No documentado en el repo | ❌ No conservado | Equipo G3 | 2026-09 (Hito 1) |
| 4 | Mi cuenta | Datos del cliente y acceso | No documentado en el repo | ❌ No conservado | Equipo G3 | 2026-09 (Hito 1) |
| 5 | Conversación | Chat con Botleta, tarjetas y acciones | No documentado en el repo | ❌ No conservado | Equipo G3 | 2026-09 (Hito 1) |
| 6 | Carrito | Revisión de productos antes del checkout | No documentado en el repo | ❌ No conservado | Equipo G3 | 2026-09 (Hito 1) |
| 7 | Checkout | Dirección, documento y pago simulado | No documentado en el repo | ❌ No conservado | Equipo G3 | 2026-09 (Hito 1) |
| 8 | Historial | Pedidos, estados y postventa | No documentado en el repo | ❌ No conservado | Equipo G3 | 2026-09 (Hito 1) |
| 9 | Detalle de pedido | Seguimiento, reclamos y devoluciones | No documentado en el repo | ❌ No conservado | Equipo G3 | 2026-09 (Hito 1) |

## Declaración de ausencia

- **Qué falta:** los exports PNG/PDF de los 9 frames y los identificadores de nodo por pantalla.
- **Por qué:** el archivo Figma es la única fuente y requiere una cuenta del equipo; no se exportaron al repositorio en septiembre y no se conservan en el historial de Git (verificado el 2026-11-30).
- **Responsables de la decisión:** [@MathiasTL](https://github.com/MathiasTL) y [@Ankarmin](https://github.com/Ankarmin).
- **Qué no se hace:** presentar el design system de octubre (Hito 2) o capturas de la UI final como si fueran los wireframes de septiembre.
- **Cómo se compensa:** la UI final y su evidencia están en [`../ux/evidencia-ui-ux.md`](../ux/evidencia-ui-ux.md); el diseño de tokens y componentes está en [`../design-system.md`](../design-system.md).

## Cómo cerrar la brecha (si se recupera el archivo)

1. Exportar cada frame a PNG/PDF y guardarlo en `docs/wireframes/exports/`.
2. Anotar el `node-id` de cada pantalla en la tabla.
3. Actualizar [`../../README.md`](../../README.md) y [`../evidencia-hito-1.md`](../evidencia-hito-1.md).
