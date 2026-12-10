# Evidencia de UI/UX mejorada — Hito 6

> **Corte:** 2026-12-09 (America/Lima).
> **Frontend auditado:** `https://g3-chatbot-frontend.vercel.app/`, commit **`89016a2`** (`development`, con los fixes de #224 y #227).
> **G6:** operativo (catálogo y promociones 200 con datos reales).
> **Issue:** [#214](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/issues/214).
> **Estado:** **Cumple (AA limpio en lo medible)**. Los 4 flujos de #224 pasan; el descuento del carrito se corrigió en #227 (`#1e7e34` sobre blanco = 5,14:1). axe: **0 critical / 0 serious** en 18 corridas.

## 1. Qué cambió desde el corte anterior

| Item | Estado al 2026-12-09 | Evidencia |
|---|---|---|
| #224 target-size del banner, compositor del chat, carrito anónimo y búsqueda | **Mergeado (`c1e241f`) y verificado en producción** | [PR #224](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/pull/224); [`verificacion/flujos.json`](verificacion/flujos.json) |
| #225 overrides de dependencias (audit en verde) | Mergeado (`f50de61`) | [PR #225](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/pull/225) |
| #227 contraste del descuento del carrito y textos verdes sobre blanco | **Mergeado (`89016a2`) y verificado en producción** | [PR #227](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/pull/227); [`verificacion/carrito-89016a2.json`](verificacion/carrito-89016a2.json) |
| Evidencia del 2026-12-06 con `d979c6f` (target-size y carrito/búsqueda roto) | **Retirada**: los hallazgos están corregidos | PR de specs #154 |

### Los 4 flujos, verificados en producción

| Flujo | Comprobación | Resultado |
|---|---|---|
| Banner (Home) | `getBoundingClientRect` de los 3 indicadores | 40×24, 24×24 y 24×24; punto visible 8×8 ✅ |
| Chat 1440 | “+” del carrusel vs compositor tras scroll al final | `bottom ≤ 719` < `composer.top = 810`; `elementFromPoint` devuelve el botón ✅ |
| Carrito anónimo | Agregar desde Home (talla), ir a `/carrito` y **recargar** | Línea “ADIDAS DURAMO SL · 42 / Negro · S/ 229.00”, subtotal S/ 229.00, descuento S/ 49.10, total S/ 179.90; conversación y count sobreviven a la recarga ✅ |
| Buscar `?q=adidas` | `200 []` | “No encontramos conversaciones con ‘adidas’.”, sin spinner ✅ |

## 2. Método de captura

- **Producción real**, sin mocks: `https://g3-chatbot-frontend.vercel.app/` en `c1e241f`; el carrito se re-midió en `89016a2` tras #227, G6 operativo.
- **Herramientas:** Playwright 1.65.1 y `@axe-core/playwright` 4.11.0 (axe-core 4.11.4), en un directorio temporal fuera de los repos.
- **Viewports:** 390 × 844 (DPR 2) y 1440 × 900 (DPR 1), `locale=es-PE`, `America/Lima`.
- **Datos:** Home con promociones y productos de G6; chat con “Nuevo chat” + `adidas` (carrusel de 10); carrito llenado desde Home (el agregado tarda ~18 s) y **recargado** en `/carrito`; búsqueda real.
- **Etiquetas axe:** `wcag2a, wcag2aa, wcag21a, wcag21aa, wcag22aa, best-practice`.

Nombres: `docs/ux/capturas/despues-2026-12-06-c1e241f-<pantalla>-<viewport>.png` (resto de pantallas) y `docs/ux/capturas/despues-2026-12-09-89016a2-carrito-<viewport>.png` (carrito corregido); axe en `docs/ux/axe/axe-<pantalla>-<viewport>.json`.

## 3. Capturas “después” (2026-12-06/09, commits c1e241f/89016a2)

| Pantalla | URL | Móvil 390×844 | Escritorio 1440×900 |
|---|---|---|---|
| Home con productos y 3 promociones | `/` | [PNG](capturas/despues-2026-12-06-c1e241f-home-390x844.png) | [PNG](capturas/despues-2026-12-06-c1e241f-home-1440x900.png) |
| Chat con búsqueda real (`adidas`, 10 tarjetas) | `/chat/<uuid>` | [PNG](capturas/despues-2026-12-06-c1e241f-chat-390x844.png) | [PNG](capturas/despues-2026-12-06-c1e241f-chat-1440x900.png) |
| Chat, estado de error | `/chat/<uuid-inválido>` | [PNG](capturas/despues-2026-12-06-c1e241f-chat-error-390x844.png) | [PNG](capturas/despues-2026-12-06-c1e241f-chat-error-1440x900.png) |
| Buscar chats (vacío) | `/buscar?q=adidas` | [PNG](capturas/despues-2026-12-06-c1e241f-buscar-390x844.png) | [PNG](capturas/despues-2026-12-06-c1e241f-buscar-1440x900.png) |
| Carrito con 1 ítem y descuento | `/carrito` | [PNG](capturas/despues-2026-12-09-89016a2-carrito-390x844.png) | [PNG](capturas/despues-2026-12-09-89016a2-carrito-1440x900.png) |
| Login (modal) | `/?abrirLogin=1` | [PNG](capturas/despues-2026-12-06-c1e241f-login-390x844.png) | [PNG](capturas/despues-2026-12-06-c1e241f-login-1440x900.png) |
| Registro (modal) | `/?abrirLogin=1` → CREAR CUENTA | [PNG](capturas/despues-2026-12-06-c1e241f-registro-390x844.png) | [PNG](capturas/despues-2026-12-06-c1e241f-registro-1440x900.png) |
| Checkout sin sesión (guard) | `/checkout` → `/` | [PNG](capturas/despues-2026-12-06-c1e241f-checkout-sin-sesion-390x844.png) | [PNG](capturas/despues-2026-12-06-c1e241f-checkout-sin-sesion-1440x900.png) |
| Pedidos sin sesión (guard) | `/pedidos` → `/` | [PNG](capturas/despues-2026-12-06-c1e241f-pedidos-sin-sesion-390x844.png) | [PNG](capturas/despues-2026-12-06-c1e241f-pedidos-sin-sesion-1440x900.png) |
| Soporte: foco visible por teclado | `/` + 3 × Tab | [PNG](capturas/despues-2026-12-06-c1e241f-foco-teclado-390x844.png) | — |

## 4. Antes vs después

Las capturas “antes” siguen siendo las cinco de `G3-Chatbot-frontend/docs/visual-*.png` (última modificación en git: [`b01d76b`](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/commit/b01d76b), 2026-10-03). Se enlazan al commit auditado:

| Pantalla | Antes | Después | Qué se ve |
|---|---|---|---|
| Home | [visual-home.png](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/c1e241f/docs/visual-home.png) | [390](capturas/despues-2026-12-06-c1e241f-home-390x844.png) · [1440](capturas/despues-2026-12-06-c1e241f-home-1440x900.png) | Banner con 3 promociones reales y tarjetas de G6 con imagen, precio, oferta y stock. |
| Chat | [visual-chat.png](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/c1e241f/docs/visual-chat.png) | [390](capturas/despues-2026-12-06-c1e241f-chat-390x844.png) · [1440](capturas/despues-2026-12-06-c1e241f-chat-1440x900.png) | Búsqueda real `adidas` con intro del bot y carrusel de 10 productos; el compositor ya no tapa el “+”. |
| Carrito | [visual-carrito.png](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/c1e241f/docs/visual-carrito.png) | [390](capturas/despues-2026-12-09-89016a2-carrito-390x844.png) · [1440](capturas/despues-2026-12-09-89016a2-carrito-1440x900.png) | Línea real, subtotal, descuento y total; el ítem sobrevive a la recarga y el descuento usa el verde AA de #227 (5,14:1). |
| Checkout | [visual-checkout.png](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/c1e241f/docs/visual-checkout.png) | [390](capturas/despues-2026-12-06-c1e241f-checkout-sin-sesion-390x844.png) · [1440](capturas/despues-2026-12-06-c1e241f-checkout-sin-sesion-1440x900.png) | Login requerido (la pantalla exige sesión). |
| Pedidos | [visual-pedidos.png](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/c1e241f/docs/visual-pedidos.png) | [390](capturas/despues-2026-12-06-c1e241f-pedidos-sin-sesion-390x844.png) · [1440](capturas/despues-2026-12-06-c1e241f-pedidos-sin-sesion-1440x900.png) | Login requerido. |
| Buscar chats | — (no existía captura) | [390](capturas/despues-2026-12-06-c1e241f-buscar-390x844.png) · [1440](capturas/despues-2026-12-06-c1e241f-buscar-1440x900.png) | Estado vacío correcto. |
| Login / Registro | — (no existía captura) | [Login 390](capturas/despues-2026-12-06-c1e241f-login-390x844.png) · [Registro 390](capturas/despues-2026-12-06-c1e241f-registro-390x844.png) | Modal con dos pestañas, foco inicial en “Cerrar” y trampa de foco. |

## 5. Reporte axe

Resumen completo y navegable: [`axe/axe-resumen.html`](axe/axe-resumen.html). Datos crudos: [`axe/`](axe/).

| Pantalla | Viewport | critical | serious | moderate | minor | Reglas |
|---|---|---:|---:|---:|---:|---|
| Home | 390 / 1440 | 0 | 0 | 1 | 0 | `page-has-heading-one` |
| Chat | 390 / 1440 | 0 | 0 | 1 | 0 | `page-has-heading-one` |
| Chat error | 390 / 1440 | 0 | 0 | 1 | 0 | `page-has-heading-one` |
| Buscar | 390 / 1440 | 0 | 0 | 1 | 0 | `page-has-heading-one` |
| Carrito | 390 / 1440 | 0 | 0 | 1 | 0 | `page-has-heading-one` |
| Login | 390 / 1440 | 0 | 0 | 0 | 0 | 1 incomplete (`color-contrast`) |
| Registro | 390 / 1440 | 0 | 0 | 0 | 0 | 1 incomplete (`color-contrast`) |
| Checkout sin sesión | 390 / 1440 | 0 | 0 | 0 | 0 | 1 incomplete (`color-contrast`) |
| Pedidos sin sesión | 390 / 1440 | 0 | 0 | 0 | 0 | 1 incomplete (`color-contrast`) |
| **Total (18 corridas)** | | **0** | **0** | **10** | **0** | |

### 5.1 Corrección verificada: contraste del descuento

| Nodo | Valores | Criterio |
|---|---|---|
| `<span class="font-semibold">S/ 49.10</span>` (línea “Descuento”) | `#1e7e34` sobre `#ffffff`, 13 px normal = **5,14:1** | 1.4.3 exige 4,5:1: **cumple** |

El defecto anterior (`#2f9e44`, 3,44:1) se corrigió en #227 con el token `--color-success-strong`; axe ya no reporta `color-contrast` en el carrito. Medición reproducible en [`verificacion/carrito-89016a2.json`](verificacion/carrito-89016a2.json).

### 5.2 moderate

- `page-has-heading-one` en Home, Chat, Chat error, Buscar y Carrito: la app usa `h2` y no tiene `h1`. Regla *best-practice* preexistente, no AA.

### 5.3 incompletos (no son violaciones)

- `color-contrast` dentro del modal (login, registro, checkout, pedidos): axe no resuelve contrastes sobre el fondo translúcido. Medidos a mano: placeholder **5,39:1**, “ENTRAR” **5,82:1**, reenvío **8,18:1**, pestañas **16,25:1** y **6,8:1**.
- Home: `color-contrast` del banner sobre el degradado; no se midió píxel a píxel.

## 6. Checklist WCAG 2.2 AA

Verificación con Playwright sobre el despliegue. Datos: [`verificacion/verificacion-manual.json`](verificacion/verificacion-manual.json).

| Criterio | Cómo se comprobó | Resultado |
|---|---|---|
| 1.3.1 Información y relaciones | DOM: `header`/`main` nativos, `h2`, modal con `role="dialog"` + `aria-modal` + `aria-labelledby` | ✅ Pasa (reserva: sin `h1`, best-practice) |
| 1.4.3 Contraste (texto) | axe + medición manual | ✅ Pasa: descuento **5,14:1**, error del chat **5,10:1**, placeholder **5,39:1**; axe sin serious |
| 1.4.10 Reflow (320 px) | viewport 320 × 640 | ✅ Pasa |
| 1.4.11 Contraste no textual | — | ⚠️ **No verificado** |
| 2.1.1 Teclado | 14 Tab en Home | ✅ Pasa (12 paradas interactivas) |
| 2.1.2 Sin trampa | 16 Tab en el modal + Escape | ✅ Pasa |
| 2.4.3 Orden de foco | secuencia registrada | ✅ Pasa |
| 2.4.7 Foco visible | `outline` en cada parada | ✅ Pasa (3 px `#4361ee`) |
| 2.4.11 Foco no oscurecido | — | ⚠️ **No verificado** |
| 2.5.8 Tamaño del objetivo | axe + medición de los indicadores del banner | ✅ Pasa: 24×24 / 40×24, punto 8×8; “+” del chat 32×32 sin solape |
| 3.3.1/3.3.2 Errores y etiquetas | axe + `aria-label` “Correo”/“Contraseña” | ✅ Pasa |
| 4.1.2 Nombre, rol, valor | axe + inspección | ✅ Pasa (`role="group"` con nombre y 3 botones) |
| 4.1.3 Mensajes de estado | `role="log"` + `aria-live="polite"` + `role="status"` “Escribiendo.”; el log crece | ✅ Pasa |
| 2.3.3 / `prefers-reduced-motion` | `reducedMotion: "reduce"` sobre el CSS servido | ✅ Pasa (`.tdot` en `none`) |
| 3.1.1 Idioma | `html lang="es"` | ✅ Pasa |

**Firmado por:** agente de evidencia (#214); revisado y aprobado por @Ankarmin (owner) el 2026-12-09.

## 7. Limitaciones

1. **Checkout y Pedidos requieren sesión.** Se captura el estado de login, no la pantalla autenticada.
2. **Lector de pantalla real no probado.** Se verificó ARIA y axe, no NVDA/VoiceOver/TalkBack; el anuncio “una sola vez” de `role="log"` no se puede garantizar sin un lector real.
3. **1.4.11 y 2.4.11 sin medir.**
4. **El carrito tarda ~5–6 s** en pintar la línea tras una recarga (404 sin conversación + 200 con conversación); funciona, pero la espera es perceptible.
5. **La búsqueda del bot responde a `adidas`, no a “zapatillas”** (comportamiento del buscador del asistente, no de la UI).
6. **Umbral interno de 44 px:** “Ver todo”, “Política de privacidad” y “Reenviar verificación” siguen por debajo en alto; cumplen AA por las excepciones de 2.5.8.
7. **Observación visual:** a 390 px el título “BUSCAR CHATS” roza el botón “INICIAR SESIÓN”.

## 8. Cómo reproducir

1. `npx playwright install chromium` en un directorio temporal con `playwright@1.65.1` y `@axe-core/playwright@4.11.0`.
2. Home: esperar `[data-testid='product-card']`.
3. Carrito: “+” del primer producto → talla → “AGREGAR AL CARRITO” (~18 s), abrir `/carrito` y **recargar**; esperar la línea.
4. Chat: “Abrir menú” → “Nuevo chat”, enviar `adidas`, esperar `[data-testid='bloque-carrusel-productos']`.
5. `new AxeBuilder({ page }).withTags(["wcag2a","wcag2aa","wcag21a","wcag21aa","wcag22aa","best-practice"]).analyze()` en cada estado.

## 9. Conclusión

Los 4 flujos que corrigió #224 **pasan en producción**: indicadores del banner de 24×24 con punto de 8×8, “+” del carrusel del chat visible y clicable a 1440, carrito anónimo que conserva el ítem tras recargar y búsqueda que muestra el estado vacío sin spinner. Los hallazgos anteriores de target-size, carrito y búsqueda quedan **retirados** de esta evidencia.

**AA limpio en lo medible:** axe no reporta critical ni serious; el descuento del carrito se corrigió en #227 (`#1e7e34`, 5,14:1) y los 4 flujos siguen pasando. El criterio de UI/UX del Hito 6 pasa a **Cumple**, con las limitaciones de §7 (sesión, lector real y 1.4.11/2.4.11).
