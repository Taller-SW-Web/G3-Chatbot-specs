# Evidencia de UI/UX mejorada — Hito 6

> **Corte:** 2026-11-30 (UTC).
> **Frontend auditado:** `https://g3-chatbot-frontend.vercel.app/`, commit **`d979c6f`** (`development`, despliegue de Vercel en `success` desde 2026-11-30 03:05 UTC).
> **Issue que cierra:** [#214](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/issues/214) (repo frontend).
> **Estado:** **AA limpio en lo medible**. axe da 0 critical / 0 serious en las 18 corridas y los 3 defectos que encontró la auditoría anterior están corregidos y verificados en producción (PR [#223](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/pull/223), `d979c6f`). Quedan limitaciones externas y dos criterios sin medir (§7).

## 1. Qué cambió desde el corte anterior

| Item | Estado al 2026-11-30 | Evidencia |
|---|---|---|
| [#209](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/issues/209) RatingPopup sin flechas ni roving tabindex | **Cerrada** | PR [#212](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/pull/212) mergeado 2026-11-29 23:42 UTC |
| [#210](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/issues/210) PII (`cliente`, `ultimoPedido`) en localStorage | **Cerrada y comprobada en el despliegue**: el estado persistido (`g3-chat-storage`) contiene `accessToken`, `expiraEn`, `chatSid`, `carrito`, `accionPendiente`, `authOpen` y `ultimaConversacionId`, y **no** `cliente` ni `ultimoPedido` | PR [#213](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/pull/213); [`verificacion/verificacion-manual.json`](verificacion/verificacion-manual.json) (`localstorage`) |
| [#211](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/issues/211) Chat sin anuncio de mensajes nuevos | **Cerrada** | PR [#216](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/pull/216) mergeado 2026-11-30 00:03 UTC |
| Defectos AA de la auditoría previa (contraste del error, placeholder, `aria-label` sin rol, `.tdot` con motion reducido) | **Corregidos y desplegados** | PR [#223](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/pull/223) mergeado como `d979c6f` |

Verificado en el despliegue, no solo en el código: el modal atrapa el foco y se cierra con Escape, el chat expone `role="log"` con `aria-live="polite"` y el feedback del bot es un `role="group"` con nombre accesible (§6).

## 2. Método de captura

- **Herramientas:** Playwright 1.65.1 (Chromium headless) y `@axe-core/playwright` 4.11.0 (axe-core 4.11.4). Se instalaron en un directorio temporal **fuera** de los repos: no se tocaron `package.json` ni `pnpm-lock.yaml` del frontend.
- **Viewports:** 390 × 844 (móvil, DPR 2) y 1440 × 900 (escritorio, DPR 1).
- **Contexto:** sesión anónima nueva por viewport, `locale=es-PE`, `timezone=America/Lima`. La conversación de chat se creó desde la UI (“Nuevo chat”), como un visitante real.
- **Etiquetas axe:** `wcag2a, wcag2aa, wcag21a, wcag21aa, wcag22aa, best-practice`.
- **Alcance:** pantallas alcanzables sin cuenta. Checkout y Pedidos exigen sesión (`AuthGuard` → `/?abrirLogin=1`), así que se captura ese estado en lugar de la pantalla autenticada.
- Cada PNG y cada JSON llevan fecha (`2026-11-30`) y commit (`d979c6f`) en el nombre o en el contenido.

Nombres: `docs/ux/capturas/despues-2026-11-30-d979c6f-<pantalla>-<viewport>.png` y `docs/ux/axe/axe-<pantalla>-<viewport>.json`.

## 3. Capturas “después” (2026-11-30, commit d979c6f)

| Pantalla | URL | Móvil 390×844 | Escritorio 1440×900 |
|---|---|---|---|
| Home | `/` | [PNG](capturas/despues-2026-11-30-d979c6f-home-390x844.png) | [PNG](capturas/despues-2026-11-30-d979c6f-home-1440x900.png) |
| Chat (con mensaje y respuesta) | `/chat/<uuid>` | [PNG](capturas/despues-2026-11-30-d979c6f-chat-390x844.png) | [PNG](capturas/despues-2026-11-30-d979c6f-chat-1440x900.png) |
| Chat, estado de error | `/chat/<uuid-inválido>` | [PNG](capturas/despues-2026-11-30-d979c6f-chat-error-390x844.png) | [PNG](capturas/despues-2026-11-30-d979c6f-chat-error-1440x900.png) |
| Buscar chats | `/buscar?q=zapatillas` | [PNG](capturas/despues-2026-11-30-d979c6f-buscar-390x844.png) | [PNG](capturas/despues-2026-11-30-d979c6f-buscar-1440x900.png) |
| Carrito (vacío) | `/carrito` | [PNG](capturas/despues-2026-11-30-d979c6f-carrito-390x844.png) | [PNG](capturas/despues-2026-11-30-d979c6f-carrito-1440x900.png) |
| Login (modal) | `/?abrirLogin=1` | [PNG](capturas/despues-2026-11-30-d979c6f-login-390x844.png) | [PNG](capturas/despues-2026-11-30-d979c6f-login-1440x900.png) |
| Registro (modal) | `/?abrirLogin=1` → CREAR CUENTA | [PNG](capturas/despues-2026-11-30-d979c6f-registro-390x844.png) | [PNG](capturas/despues-2026-11-30-d979c6f-registro-1440x900.png) |
| Checkout sin sesión (guard) | `/checkout` → `/` | [PNG](capturas/despues-2026-11-30-d979c6f-checkout-sin-sesion-390x844.png) | [PNG](capturas/despues-2026-11-30-d979c6f-checkout-sin-sesion-1440x900.png) |
| Pedidos sin sesión (guard) | `/pedidos` → `/` | [PNG](capturas/despues-2026-11-30-d979c6f-pedidos-sin-sesion-390x844.png) | [PNG](capturas/despues-2026-11-30-d979c6f-pedidos-sin-sesion-1440x900.png) |
| Soporte: foco visible por teclado | `/` + 3 × Tab | [PNG](capturas/despues-2026-11-30-d979c6f-foco-teclado-390x844.png) | — |

Checkout y Pedidos producen **la misma pantalla de login** por diseño (`AuthGuard` guarda la ruta pendiente y abre el modal); se conservan ambas para probar que cada ruta se protege.

## 4. Antes vs después

Las capturas “antes” son las cinco de `G3-Chatbot-frontend/docs/visual-*.png`. Según git, su última modificación es el commit [`b01d76b`](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/commit/b01d76b) (2026-10-03) y ningún commit posterior las tocó; la fecha 2026-11-26 que cita #214 corresponde al corte documental, no al commit de las imágenes. Se enlazan al commit auditado para que el enlace sea estable:

| Pantalla | Antes | Después | Qué se ve |
|---|---|---|---|
| Home | [visual-home.png](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/d979c6f/docs/visual-home.png) | [390](capturas/despues-2026-11-30-d979c6f-home-390x844.png) · [1440](capturas/despues-2026-11-30-d979c6f-home-1440x900.png) | Antes: banner “ENCUENTRA TU PRÓXIMA META” y tarjetas con datos de demo. Después: mismo esqueleto visual, pero el catálogo responde 503 (G6) y la pantalla muestra el **estado de error con “Reintentar”**. |
| Chat | [visual-chat.png](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/d979c6f/docs/visual-chat.png) | [390](capturas/despues-2026-11-30-d979c6f-chat-390x844.png) · [1440](capturas/despues-2026-11-30-d979c6f-chat-1440x900.png) | Antes: respuesta con opciones y acciones. Después: mensaje del usuario y respuesta degradada (“No puedo consultar los productos…”), con `role="log"` y feedback accesible. |
| Carrito | [visual-carrito.png](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/d979c6f/docs/visual-carrito.png) | [390](capturas/despues-2026-11-30-d979c6f-carrito-390x844.png) · [1440](capturas/despues-2026-11-30-d979c6f-carrito-1440x900.png) | Antes: carrito vacío con cupón, subtotal y “IR A PAGAR”. Después: vacío, sin cupón ni CTA de pago (no hay ítems que pagar). |
| Checkout | [visual-checkout.png](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/d979c6f/docs/visual-checkout.png) | [390](capturas/despues-2026-11-30-d979c6f-checkout-sin-sesion-390x844.png) · [1440](capturas/despues-2026-11-30-d979c6f-checkout-sin-sesion-1440x900.png) | Antes: formulario completo con datos de demo. Después: **login requerido**, porque la pantalla exige sesión. |
| Pedidos | [visual-pedidos.png](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/d979c6f/docs/visual-pedidos.png) | [390](capturas/despues-2026-11-30-d979c6f-pedidos-sin-sesion-390x844.png) · [1440](capturas/despues-2026-11-30-d979c6f-pedidos-sin-sesion-1440x900.png) | Antes: historial con un pedido en camino. Después: **login requerido**. |
| Buscar chats | — (no existía captura) | [390](capturas/despues-2026-11-30-d979c6f-buscar-390x844.png) · [1440](capturas/despues-2026-11-30-d979c6f-buscar-1440x900.png) | Búsqueda sin resultados para un visitante anónimo. |
| Login / Registro | — (no existía captura) | [Login 390](capturas/despues-2026-11-30-d979c6f-login-390x844.png) · [Registro 390](capturas/despues-2026-11-30-d979c6f-registro-390x844.png) | Modal con dos pestañas, foco inicial en “Cerrar” y trampa de foco. |

**Honestidad sobre la comparación:** las capturas “antes” muestran el badge de desarrollo de Next.js (círculo “N” abajo a la izquierda) y datos de demo, así que **no son reproducibles 1:1 contra producción**. La comparación válida es de estructura y estados (banner, tarjetas, cabecera, modal), no de contenido: hoy G6 está caído y no hay productos reales que mostrar.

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

### 5.1 Defectos corregidos en `d979c6f` (verificados en producción)

| Defecto | Antes | Ahora | Fix |
|---|---|---|---|
| Título del error del chat, 14 px bold sobre `#fff5f5` | 4,21:1 ❌ | **5,10:1** ✅ | `--color-error-strong: #c92a2a` (#223) |
| Placeholder del login sobre blanco | 3,40:1 ❌ (composición al 50 % del color de texto) | **5,39:1** ✅ | `--color-text-placeholder: #6f6a5e` en `@layer base` (#223) |
| `div[aria-label="Calificar respuesta"]` sin rol | `aria-prohibited-attr` (serious, *incomplete*) | `role="group"` con nombre accesible y 3 botones ✅ | #223 |
| `.tdot` con `prefers-reduced-motion: reduce` | `typing-dot` infinito ⚠️ | `animation-name: none` ✅ | #223 |

Medición en el DOM de producción: [`verificacion/contraste.json`](verificacion/contraste.json) y [`verificacion/verificacion-manual.json`](verificacion/verificacion-manual.json) (`contraste_manual`, `reduced_motion_reduce`, `chat_vivo.feedback`).

Los nodos que axe sigue marcando como *incomplete* dentro del modal (input de correo, contraseña, botón “ENTRAR” y enlace de reenvío) no son violaciones: axe no resuelve contrastes sobre el fondo translúcido del diálogo. Medidos a mano cumplen: placeholder **5,39:1**, botón “ENTRAR” **5,82:1**, enlace de reenvío **8,18:1**, pestañas **16,25:1** y **6,8:1**.

### 5.2 moderate

- `page-has-heading-one` en Home, Chat, Chat error, Buscar y Carrito: la app usa `h2` para los títulos de pantalla y **no hay `h1`**. Es regla *best-practice*, no requisito AA, y es **preexistente**: no cambió con #223 y no bloquea el criterio. Queda anotado como mejora opcional de estructura.

## 6. Checklist WCAG 2.2 AA

Verificación con Playwright sobre el despliegue (no solo lectura de código). Datos crudos: [`verificacion/verificacion-manual.json`](verificacion/verificacion-manual.json).

| Criterio | Cómo se comprobó | Resultado |
|---|---|---|
| 1.3.1 Información y relaciones | DOM: `header` y `main` nativos, títulos con `h2`, modal con `role="dialog"` + `aria-modal="true"` + `aria-labelledby="auth-modal-titulo"`; axe sin violaciones con etiqueta WCAG | ✅ Pasa, con la reserva del `h1` ausente (best-practice) |
| 1.4.3 Contraste (texto) | axe (0 serious) + medición manual de nodos incompletos | ✅ Pasa: error del chat **5,10:1**, placeholder del login **5,39:1** |
| 1.4.10 Reflow (320 px) | viewport 320 × 640, `scrollWidth` vs `innerWidth` | ✅ Pasa (320 = 320, sin scroll horizontal) |
| 1.4.11 Contraste de elementos no textuales | — | ⚠️ **No verificado**: no se midió borde de inputs ni anillo de foco contra el fondo |
| 2.1.1 Teclado | 14 pulsaciones de Tab en Home; `select` y `input` operables | ✅ Pasa (12 paradas interactivas, todas alcanzables; el ciclo termina en `body`) |
| 2.1.2 Sin trampa de teclado | 16 Tab dentro del modal + Escape | ✅ Pasa: el foco no sale del diálogo y Escape lo cierra. El foco vuelve a `<body>`, no al disparador (recomendación del patrón APG, no requisito AA) |
| 2.4.3 Orden de foco | secuencia de Tab registrada | ✅ Pasa: cabecera → contenido → compositor del chat |
| 2.4.7 Foco visible | `outline` calculado en cada parada | ✅ Pasa: `outline: 3px solid #4361ee` en todas las paradas |
| 2.4.11 Foco no oscurecido | — | ⚠️ **No verificado**: el compositor del chat es fijo y podría tapar un elemento enfocado al hacer scroll |
| 2.5.8 Tamaño del objetivo | medición de todos los `a/button/input/select` a 390 px | ✅ Pasa con excepciones: “Ver todo” (49×18) cumple por espaciado (52 px al vecino más cercano); “Política de privacidad” (121×15) y “¿No verificaste tu correo? Reenviar verificación” (288×18) son objetivos de texto cuyo alto fija el `line-height`, exentos por la excepción *inline*. Los tres quedan **por debajo del umbral interno de 44 px** |
| 3.3.1/3.3.2 Errores y etiquetas | axe sin reglas `label`/`form-field-multiple-labels` incumplidas + `aria-label` “Correo” y “Contraseña” en el DOM | ✅ Pasa |
| 4.1.2 Nombre, rol, valor | axe (0 violaciones) + inspección del nodo | ✅ Pasa: `role="group"` con `aria-label="Calificar respuesta"` |
| 4.1.3 Mensajes de estado | `role="log"` + `aria-live="polite"` + `aria-relevant="additions"`; `role="status"` “Escribiendo.”; el log crece al responder | ✅ Pasa (fix de #211 verificado en producción) |
| 2.3.3 / `prefers-reduced-motion` | `reducedMotion: "reduce"` y `animation-name` calculado en el CSS servido | ✅ Pasa: `.shimmer` y `.screen-enter` en `none`, y **`.tdot` en `none`** (antes seguía animándose) |
| 3.1.1 Idioma | `html lang="es"` | ✅ Pasa |

**Firmado por:** agente de evidencia (#214); revisado y aprobado por @Ankarmin (owner) el 2026-11-30. Datos reproducibles en este directorio.

## 7. Limitaciones

1. **G6 Productos caído (catálogo 503).** `GET /api/v1/catalogo/productos` y `/promociones` responden `503 SERVICIO_NO_DISPONIBLE` (ver [`verificacion/captura-log.json`](verificacion/captura-log.json)). Consecuencias visibles y **no ocultadas**: Home muestra “El catálogo no está disponible ahora…”; el chat responde “No puedo consultar los productos en este momento…”; el carrito está vacío porque no se puede agregar nada; el “después” no se puede comparar con el “antes” en contenido de producto.
2. **Checkout y Pedidos requieren sesión.** Se captura el estado de login, no la pantalla autenticada. La auditoría axe de esas dos pantallas queda pendiente.
3. **Carrito con ítems no auditado.** Sin catálogo no hay forma de llenarlo; los contrastes y targets del carrito con líneas, cupón y total siguen sin verificar en esta versión.
4. **Lector de pantalla real no probado.** Se verificó el Árbol de Accesibilidad vía ARIA/axe, no con NVDA, VoiceOver ni TalkBack. El anuncio “una sola vez” de `role="log"` no se puede garantizar sin un lector real.
5. **1.4.11 y 2.4.11 sin medir** (ver checklist): no son fallos, son huecos de verificación.
6. **Umbral interno de 44 px:** tres objetivos de texto (“Ver todo”, “Política de privacidad” y “Reenviar verificación”) están por debajo en alto. Cumplen AA por las excepciones de 2.5.8, pero no el criterio propio del equipo.
7. **La búsqueda puede tardar.** En la re-captura del 2026-11-30, `/buscar?q=…` mantuvo “Buscando conversaciones…” más de 25 s en 2 de 6 intentos; se reintentó hasta capturar el estado resuelto. No hay timeout ni mensaje de error visible.
8. **Observación visual, no WCAG:** a 390 px el título “BUSCAR CHATS” queda pegado al botón “INICIAR SESIÓN” (la “S” final toca el borde del botón). A 1440 px no ocurre.

## 8. Cómo reproducir

1. `npx playwright install chromium` en un directorio temporal con `playwright@1.65.1` y `@axe-core/playwright@4.11.0`.
2. Abrir `https://g3-chatbot-frontend.vercel.app/` con viewport 390×844 y 1440×900, `locale=es-PE`.
3. Para el chat: “Abrir menú” → “Nuevo chat”, enviar un mensaje y esperar la respuesta; para Checkout/Pedidos: navegar a `/checkout` y `/pedidos` sin sesión.
4. `new AxeBuilder({ page }).withTags(["wcag2a","wcag2aa","wcag21a","wcag21aa","wcag22aa","best-practice"]).analyze()` en cada estado y guardar el JSON.

## 9. Conclusión

La evidencia está completa y es la final: 19 capturas con fecha y commit `d979c6f`, comparación con las cinco previas, 18 corridas de axe **sin critical ni serious** y un checklist WCAG 2.2 AA verificado en el navegador. Los tres defectos de la auditoría anterior (contraste del error, contraste del placeholder y `aria-label` sin rol) y el gap de `prefers-reduced-motion` están corregidos en producción y medidos con sus valores nuevos.

Lo que queda abierto no es un fallo AA demostrado: son limitaciones de alcance (G6 caído, pantallas con sesión, carrito con ítems, lector de pantalla real) y dos criterios sin medir (1.4.11 y 2.4.11). Con eso, #214 puede cerrarse con honestidad y el criterio de UI/UX del Hito 6 pasa a **Cumple con esas limitaciones declaradas**.
