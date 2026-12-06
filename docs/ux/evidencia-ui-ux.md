# Evidencia de UI/UX mejorada — Hito 6

> **Corte:** 2026-12-06 (America/Lima; 06:0x–06:2x UTC).
> **Frontend auditado:** `https://g3-chatbot-frontend.vercel.app/`, commit **`d979c6f`** (`development`).
> **G6:** operativo al corte (catálogo y promociones responden 200 con datos reales).
> **Issue:** [#214](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/issues/214).
> **Estado:** **Parcial**. Los fixes AA de #223 siguen correctos, pero con G6 arriba aparecieron **3 `serious` de `target-size`** (2.5.8) que la evidencia anterior no podía ver, y **2 defectos funcionales** en Carrito y Buscar. No se puede declarar “AA limpio” todavía.

## 1. Qué cambió desde el corte anterior

| Item | Estado al 2026-12-06 | Evidencia |
|---|---|---|
| [G6 Productos](https://github.com/Taller-SW-Web/G6-Productos-Ofertas-backend) | **Operativo**: `/catalogo/productos` y `/catalogo/promociones` 200 con datos reales | [`verificacion/captura-log.json`](verificacion/captura-log.json) |
| Fixes AA de #223 (contraste error, placeholder, `role="group"`, `.tdot`) | **Desplegados y re-verificados**: 5,10:1 y 5,39:1; `role="group"` con 3 botones; `.tdot` en `animation-name: none` con `reduce` | PR [#223](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/pull/223); [`verificacion/verificacion-manual.json`](verificacion/verificacion-manual.json) |
| Evidencia del 2026-11-30 (`6109b47` y `d979c6f` con G6 caído) | **Retirada** de Home/Chat/Buscar/Carrito: ya no representa lo que ve un usuario | PR de specs [#149](https://github.com/Taller-SW-Web/G3-Chatbot-specs/pull/149) |

## 2. Método de captura

- **Herramientas:** Playwright 1.65.1 (Chromium headless) y `@axe-core/playwright` 4.11.0 (axe-core 4.11.4), instalados en un directorio temporal **fuera** de los repos.
- **Viewports:** 390 × 844 (móvil, DPR 2) y 1440 × 900 (escritorio, DPR 1).
- **Contexto:** sesión anónima nueva por viewport, `locale=es-PE`, `timezone=America/Lima`.
- **Datos reales:** Home cargó las 3 promociones y los productos de G6; el chat se abrió con “Nuevo chat” y se envió `adidas` (búsqueda real: 18 productos, 10 en el carrusel); el carrito se llenó agregando el primer producto de Home (talla 42) desde la UI.
- **Etiquetas axe:** `wcag2a, wcag2aa, wcag21a, wcag21aa, wcag22aa, best-practice`.
- **Alcance:** pantallas alcanzables sin cuenta. Checkout y Pedidos exigen sesión (`AuthGuard` → `/?abrirLogin=1`), así que se captura ese estado.
- **Fecha real de ejecución:** 2026-12-06 01:0x–01:4x America/Lima (06:0x–06:4x UTC). Los PNG y los JSON llevan esa fecha y el commit `d979c6f`.

Nombres: `docs/ux/capturas/despues-2026-12-06-d979c6f-<pantalla>-<viewport>.png` y `docs/ux/axe/axe-<pantalla>-<viewport>.json`.

## 3. Capturas “después” (2026-12-06, commit d979c6f, G6 operativo)

| Pantalla | URL | Móvil 390×844 | Escritorio 1440×900 |
|---|---|---|---|
| Home con productos y 3 promociones | `/` | [PNG](capturas/despues-2026-12-06-d979c6f-home-390x844.png) | [PNG](capturas/despues-2026-12-06-d979c6f-home-1440x900.png) |
| Chat con búsqueda real (`adidas`, 10 tarjetas) | `/chat/<uuid>` | [PNG](capturas/despues-2026-12-06-d979c6f-chat-390x844.png) | [PNG](capturas/despues-2026-12-06-d979c6f-chat-1440x900.png) |
| Chat, estado de error | `/chat/<uuid-inválido>` | [PNG](capturas/despues-2026-12-06-d979c6f-chat-error-390x844.png) | [PNG](capturas/despues-2026-12-06-d979c6f-chat-error-1440x900.png) |
| Buscar chats (estado real: carga sin resolver) | `/buscar?q=adidas` | [PNG](capturas/despues-2026-12-06-d979c6f-buscar-390x844.png) | [PNG](capturas/despues-2026-12-06-d979c6f-buscar-1440x900.png) |
| Carrito (estado real: vacío con 1 ítem en la API) | `/carrito` | [PNG](capturas/despues-2026-12-06-d979c6f-carrito-390x844.png) | [PNG](capturas/despues-2026-12-06-d979c6f-carrito-1440x900.png) |
| Login (modal) | `/?abrirLogin=1` | [PNG](capturas/despues-2026-12-06-d979c6f-login-390x844.png) | [PNG](capturas/despues-2026-12-06-d979c6f-login-1440x900.png) |
| Registro (modal) | `/?abrirLogin=1` → CREAR CUENTA | [PNG](capturas/despues-2026-12-06-d979c6f-registro-390x844.png) | [PNG](capturas/despues-2026-12-06-d979c6f-registro-1440x900.png) |
| Checkout sin sesión (guard) | `/checkout` → `/` | [PNG](capturas/despues-2026-12-06-d979c6f-checkout-sin-sesion-390x844.png) | [PNG](capturas/despues-2026-12-06-d979c6f-checkout-sin-sesion-1440x900.png) |
| Pedidos sin sesión (guard) | `/pedidos` → `/` | [PNG](capturas/despues-2026-12-06-d979c6f-pedidos-sin-sesion-390x844.png) | [PNG](capturas/despues-2026-12-06-d979c6f-pedidos-sin-sesion-1440x900.png) |
| Soporte: foco visible por teclado | `/` + 3 × Tab | [PNG](capturas/despues-2026-12-06-d979c6f-foco-teclado-390x844.png) | — |

## 4. Antes vs después

Las capturas “antes” son las cinco de `G3-Chatbot-frontend/docs/visual-*.png` (última modificación en git: [`b01d76b`](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/commit/b01d76b), 2026-10-03; la fecha 2026-11-26 que cita #214 es la del corte documental). Se enlazan al commit auditado:

| Pantalla | Antes | Después | Qué se ve |
|---|---|---|---|
| Home | [visual-home.png](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/d979c6f/docs/visual-home.png) | [390](capturas/despues-2026-12-06-d979c6f-home-390x844.png) · [1440](capturas/despues-2026-12-06-d979c6f-home-1440x900.png) | Antes: banner y tarjetas con datos de demo. Después: banner con 3 promociones reales y tarjetas de G6 con imagen, precio, oferta y stock. |
| Chat | [visual-chat.png](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/d979c6f/docs/visual-chat.png) | [390](capturas/despues-2026-12-06-d979c6f-chat-390x844.png) · [1440](capturas/despues-2026-12-06-d979c6f-chat-1440x900.png) | Antes: respuesta con opciones y acciones. Después: búsqueda real `adidas` con intro del bot y carrusel de 10 productos. |
| Carrito | [visual-carrito.png](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/d979c6f/docs/visual-carrito.png) | [390](capturas/despues-2026-12-06-d979c6f-carrito-390x844.png) · [1440](capturas/despues-2026-12-06-d979c6f-carrito-1440x900.png) | Antes: vacío con cupón y “IR A PAGAR”. Después: **sigue mostrando el estado vacío aunque el carrito anónimo tiene 1 ítem** (defecto, §7). |
| Checkout | [visual-checkout.png](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/d979c6f/docs/visual-checkout.png) | [390](capturas/despues-2026-12-06-d979c6f-checkout-sin-sesion-390x844.png) · [1440](capturas/despues-2026-12-06-d979c6f-checkout-sin-sesion-1440x900.png) | Antes: formulario con datos de demo. Después: **login requerido** (la pantalla exige sesión). |
| Pedidos | [visual-pedidos.png](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/d979c6f/docs/visual-pedidos.png) | [390](capturas/despues-2026-12-06-d979c6f-pedidos-sin-sesion-390x844.png) · [1440](capturas/despues-2026-12-06-d979c6f-pedidos-sin-sesion-1440x900.png) | Antes: historial con un pedido en camino. Después: **login requerido**. |
| Buscar chats | — (no existía captura) | [390](capturas/despues-2026-12-06-d979c6f-buscar-390x844.png) · [1440](capturas/despues-2026-12-06-d979c6f-buscar-1440x900.png) | Estado real: “Buscando conversaciones…” indefinido (defecto, §7). |
| Login / Registro | — (no existía captura) | [Login 390](capturas/despues-2026-12-06-d979c6f-login-390x844.png) · [Registro 390](capturas/despues-2026-12-06-d979c6f-registro-390x844.png) | Modal con dos pestañas, foco inicial en “Cerrar” y trampa de foco. |

## 5. Reporte axe

Resumen completo y navegable: [`axe/axe-resumen.html`](axe/axe-resumen.html). Datos crudos: [`axe/`](axe/).

| Pantalla | Viewport | critical | serious | moderate | minor | Reglas |
|---|---|---:|---:|---:|---:|---|
| Home | 390 / 1440 | 0 | **1** | 1 | 0 | **`target-size`** (3 nodos), `page-has-heading-one` |
| Chat | 390 | 0 | 0 | 1 | 0 | `page-has-heading-one` |
| Chat | 1440 | 0 | **1** | 1 | 0 | **`target-size`** (1 nodo), `page-has-heading-one` |
| Chat error | 390 / 1440 | 0 | 0 | 1 | 0 | `page-has-heading-one` |
| Buscar | 390 / 1440 | 0 | 0 | 1 | 0 | `page-has-heading-one` |
| Carrito | 390 / 1440 | 0 | 0 | 1 | 0 | `page-has-heading-one` |
| Login | 390 / 1440 | 0 | 0 | 0 | 0 | 1 incomplete (`color-contrast`) |
| Registro | 390 / 1440 | 0 | 0 | 0 | 0 | 1 incomplete (`color-contrast`) |
| Checkout sin sesión | 390 / 1440 | 0 | 0 | 0 | 0 | 1 incomplete (`color-contrast`) |
| Pedidos sin sesión | 390 / 1440 | 0 | 0 | 0 | 0 | 1 incomplete (`color-contrast`) |
| **Total (18 corridas)** | | **0** | **3** | **8** | **0** | |

### 5.1 serious: `target-size` (WCAG 2.5.8)

| Nodo | Tamaño / espacio | Por qué falla |
|---|---|---|
| Home · indicadores del carrusel de banners (`Banner 1/2/3: CHATBOT · …`) | 24×8 y 8×8 px; espacio seguro 20 px y 4 px | El objetivo mide menos de 24×24 y no cumple la excepción de espaciado. Aparecen solo con **2+ promociones reales**; con G6 caído había un único banner y no se renderizaban. |
| Chat 1440 · `button[aria-label="Agregar adidas Duramo SL"]` | 32×10,5 px visibles; espacio seguro 9,6 px | El compositor fijo tapa parte del botón “+” del carrusel. Es dependiente del scroll. |

Ambos son defectos reales de la UI, no falsos positivos de axe: el propio checklist manual mide los mismos indicadores del banner en 24×8 / 8×8 px ([`verificacion/verificacion-manual.json`](verificacion/verificacion-manual.json), `tap_targets.home`).

### 5.2 moderate

- `page-has-heading-one` en Home, Chat, Chat error, Buscar y Carrito: la app usa `h2` y no tiene `h1`. Regla *best-practice*, no AA, preexistente.

### 5.3 incompletos (no son violaciones)

- `color-contrast` dentro del modal (login, registro, checkout y pedidos): axe no resuelve contrastes sobre el fondo translúcido. Medidos a mano cumplen: placeholder **5,39:1**, “ENTRAR” **5,82:1**, reenvío **8,18:1**, pestañas **16,25:1** y **6,8:1**.
- Home: `color-contrast` del banner sobre el degradado oscuro; el texto del banner se leyó visualmente y no se midió píxel a píxel.

## 6. Checklist WCAG 2.2 AA

Verificación con Playwright sobre el despliegue. Datos: [`verificacion/verificacion-manual.json`](verificacion/verificacion-manual.json).

| Criterio | Cómo se comprobó | Resultado |
|---|---|---|
| 1.3.1 Información y relaciones | DOM: `header` y `main` nativos, títulos con `h2`, modal con `role="dialog"` + `aria-modal` + `aria-labelledby` | ✅ Pasa, con la reserva del `h1` ausente (best-practice) |
| 1.4.3 Contraste (texto) | axe + medición manual | ✅ Pasa: error del chat **5,10:1**, placeholder **5,39:1** |
| 1.4.10 Reflow (320 px) | viewport 320 × 640 | ✅ Pasa (sin scroll horizontal) |
| 1.4.11 Contraste no textual | — | ⚠️ **No verificado** |
| 2.1.1 Teclado | 14 Tab en Home | ✅ Pasa (12 paradas interactivas) |
| 2.1.2 Sin trampa | 16 Tab en el modal + Escape | ✅ Pasa (el foco no sale; Escape cierra) |
| 2.4.3 Orden de foco | secuencia registrada | ✅ Pasa |
| 2.4.7 Foco visible | `outline` en cada parada | ✅ Pasa (3 px `#4361ee`) |
| 2.4.11 Foco no oscurecido | — | ⚠️ **No verificado** (el caso del “+” tapado por el compositor apunta a que puede fallar) |
| 2.5.8 Tamaño del objetivo | axe + medición de todos los objetivos a 390 px | ❌ **Falla**: indicadores del banner 24×8 / 8×8 (Home) y “+” del carrusel tapado a 1440 (Chat). “Ver todo” y los enlaces de texto pasan por espaciado / excepción *inline* |
| 3.3.1/3.3.2 Errores y etiquetas | axe + `aria-label` “Correo”/“Contraseña” | ✅ Pasa |
| 4.1.2 Nombre, rol, valor | axe + inspección | ✅ Pasa (`role="group"` con nombre y 3 botones) |
| 4.1.3 Mensajes de estado | `role="log"` + `aria-live="polite"` + `role="status"` “Escribiendo.”; el log crece | ✅ Pasa |
| 2.3.3 / `prefers-reduced-motion` | `reducedMotion: "reduce"` sobre el CSS servido | ✅ Pasa (`.tdot` en `none`) |
| 3.1.1 Idioma | `html lang="es"` | ✅ Pasa |

**Firmado por:** agente de evidencia (#214); revisado y aprobado por @Ankarmin (owner) el 2026-11-30 para el corte anterior. Este corte del 2026-12-06 **no** tiene revisión del owner todavía.

## 7. Defectos y limitaciones

### 7.1 Defectos abiertos (encontrados con G6 arriba)

1. **`target-size` en el carrusel de banners (Home).** Los indicadores miden 24×8 y 8×8 px; fallan 2.5.8 en los dos viewports. Fix sugerido: agrandar el área táctil a ≥24×24 px (o convertir los indicadores en no interactivos y dejar la navegación por los botones laterales/swipe).
2. **Carrito anónimo no renderiza el ítem.** Con 1 producto agregado desde Home (`POST /api/v1/carrito/items` 200; `GET /api/v1/carrito?conversacionId=…` **200 con `lineas: 1`, `subtotal: 229`**), `/carrito` muestra “Tu carrito está vacío” tras 30 s, tanto por navegación SPA como por carga directa. Evidencia en [`axe/axe-carrito-390x844.json`](axe/axe-carrito-390x844.json) (`contexto.apiCarrito` y `textoUI`).
3. **Buscar chats se queda cargando.** `GET /api/v1/chat/conversaciones/buscar?q=adidas&pagina=1` responde **200 `[]`** y la UI mantiene “Buscando conversaciones…” más de 100 s, sin estado vacío ni error. Evidencia en [`axe/axe-buscar-390x844.json`](axe/axe-buscar-390x844.json) (`contexto.apiBuscar` y `textoUI`).
4. **Botón “+” del carrusel del chat tapado por el compositor a 1440.** `target-size` por oclusión parcial (32×10,5 px visibles); depende del scroll.

### 7.2 Limitaciones de alcance

1. **Checkout y Pedidos requieren sesión.** Se captura el estado de login, no la pantalla autenticada.
2. **Carrito con ítems no se pudo revisar visualmente** por el defecto §7.1.2: la API devuelve la línea, la UI no la muestra.
3. **Lector de pantalla real no probado.** Se verificó ARIA y axe, no NVDA/VoiceOver/TalkBack; el anuncio “una sola vez” de `role="log"` no se puede garantizar sin un lector real.
4. **1.4.11 y 2.4.11 sin medir.**
5. **Búsqueda del chat:** `adidas` devuelve 10 tarjetas; `zapatillas` o “zapatillas running talla 42” no devuelven resultados (comportamiento del buscador del bot, no de la UI). Se capturó la consulta que sí produce tarjetas y se documenta la que no.
6. **Umbral interno de 44 px** (criterio del equipo, no AA): además de los indicadores del banner, “Ver todo”, “Política de privacidad” y “Reenviar verificación” siguen por debajo en alto.
7. **Observación visual:** a 390 px el título “BUSCAR CHATS” toca el botón “INICIAR SESIÓN”.

## 8. Cómo reproducir

1. `npx playwright install chromium` en un directorio temporal con `playwright@1.65.1` y `@axe-core/playwright@4.11.0`.
2. Home: esperar `[data-testid='product-card']` (G6 tarda ~10 s en la primera carga).
3. Carrito: en Home, “+” del primer producto → talla 42 → “AGREGAR AL CARRITO” (tarda 12–20 s), luego abrir `/carrito`.
4. Chat: “Abrir menú” → “Nuevo chat”, enviar `adidas`, esperar `[data-testid='bloque-carrusel-productos']`.
5. `new AxeBuilder({ page }).withTags(["wcag2a","wcag2aa","wcag21a","wcag21aa","wcag22aa","best-practice"]).analyze()` en cada estado.

## 9. Conclusión

La evidencia está refrescada con G6 operativo: Home muestra productos y promociones reales, el chat responde con un carrusel de 10 productos y las capturas ya no dependen de un catálogo caído.

Pero el resultado **no** es “AA limpio”: axe pasa de 0 a **3 serious de `target-size`** en cuanto hay contenido real (indicadores del banner y “+” del carrusel tapado), y dos flujos se ven rotos en la UI (carrito que no renderiza su ítem y búsqueda que no sale del estado de carga). #214 puede cerrarse como “evidencia entregada”, pero el criterio de UI/UX del Hito 6 vuelve a **Parcial** hasta que se corrijan esos cuatro puntos; son cambios pequeños y localizados.

La evidencia del 2026-11-30 queda retirada de estas cuatro pantallas para no mostrar un estado que ya no existe.
