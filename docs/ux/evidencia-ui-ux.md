# Evidencia de UI/UX mejorada — Hito 6

> **Corte:** 2026-11-30.
> **Frontend auditado:** `https://g3-chatbot-frontend.vercel.app/`, commit **`6109b47`** (`development`).
> **Issue que cierra:** [#214](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/issues/214) (repo frontend).
> **Estado:** la evidencia que pedía #214 **existe y está enlazada**; la accesibilidad **no está limpia**: quedan 3 defectos AA (2 de contraste y 1 de ARIA), un gap de `prefers-reduced-motion` y una limitación externa (G6 caído) que impide el “después” con catálogo real.

## 1. Qué cambió desde el corte anterior

| Item | Estado al 2026-11-30 | Evidencia |
|---|---|---|
| [#209](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/issues/209) RatingPopup sin flechas ni roving tabindex | **Cerrada** | PR [#212](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/pull/212) mergeado 2026-11-29 23:42 UTC |
| [#210](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/issues/210) PII (`cliente`, `ultimoPedido`) en localStorage | **Cerrada y comprobada en el despliegue**: el estado persistido (`g3-chat-storage`) contiene `accessToken`, `expiraEn`, `chatSid`, `carrito`, `accionPendiente`, `authOpen` y `ultimaConversacionId`, y **no** `cliente` ni `ultimoPedido` | PR [#213](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/pull/213) mergeado 2026-11-29 23:56 UTC; [`verificacion/verificacion-manual.json`](verificacion/verificacion-manual.json) (`localstorage`) |
| [#211](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/issues/211) Chat sin anuncio de mensajes nuevos | **Cerrada** | PR [#216](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/pull/216) mergeado 2026-11-30 00:03 UTC |

Verificado en el despliegue, no solo en el código: el modal atrapa el foco y se cierra con Escape, y el chat expone `role="log"` con `aria-live="polite"` (§6).

## 2. Método de captura

- **Herramientas:** Playwright 1.65.1 (Chromium headless) y `@axe-core/playwright` 4.11.0 (axe-core 4.11.4). Se instalaron en un directorio temporal **fuera** de los repos: no se tocaron `package.json` ni `pnpm-lock.yaml` del frontend.
- **Viewports:** 390 × 844 (móvil, DPR 2) y 1440 × 900 (escritorio, DPR 1).
- **Contexto:** sesión anónima nueva por viewport, `locale=es-PE`, `timezone=America/Lima`. La conversación de chat se creó desde la UI (“Nuevo chat”), como un visitante real.
- **Etiquetas axe:** `wcag2a, wcag2aa, wcag21a, wcag21aa, wcag22aa, best-practice`.
- **Alcance:** pantallas alcanzables sin cuenta. Checkout y Pedidos exigen sesión (`AuthGuard` → `/?abrirLogin=1`), así que se captura ese estado en lugar de la pantalla autenticada.
- Cada PNG y cada JSON lleva fecha (`2026-11-30`) y commit (`6109b47`) en el nombre o en el contenido.

Nombres: `docs/ux/capturas/despues-2026-11-30-6109b47-<pantalla>-<viewport>.png` y `docs/ux/axe/axe-<pantalla>-<viewport>.json`.

## 3. Capturas “después” (2026-11-30, commit 6109b47)

| Pantalla | URL | Móvil 390×844 | Escritorio 1440×900 |
|---|---|---|---|
| Home | `/` | [PNG](capturas/despues-2026-11-30-6109b47-home-390x844.png) | [PNG](capturas/despues-2026-11-30-6109b47-home-1440x900.png) |
| Chat (con mensaje y respuesta) | `/chat/<uuid>` | [PNG](capturas/despues-2026-11-30-6109b47-chat-390x844.png) | [PNG](capturas/despues-2026-11-30-6109b47-chat-1440x900.png) |
| Chat, estado de error | `/chat/<uuid-inválido>` | [PNG](capturas/despues-2026-11-30-6109b47-chat-error-390x844.png) | [PNG](capturas/despues-2026-11-30-6109b47-chat-error-1440x900.png) |
| Buscar chats | `/buscar?q=zapatillas` | [PNG](capturas/despues-2026-11-30-6109b47-buscar-390x844.png) | [PNG](capturas/despues-2026-11-30-6109b47-buscar-1440x900.png) |
| Carrito (vacío) | `/carrito` | [PNG](capturas/despues-2026-11-30-6109b47-carrito-390x844.png) | [PNG](capturas/despues-2026-11-30-6109b47-carrito-1440x900.png) |
| Login (modal) | `/?abrirLogin=1` | [PNG](capturas/despues-2026-11-30-6109b47-login-390x844.png) | [PNG](capturas/despues-2026-11-30-6109b47-login-1440x900.png) |
| Registro (modal) | `/?abrirLogin=1` → CREAR CUENTA | [PNG](capturas/despues-2026-11-30-6109b47-registro-390x844.png) | [PNG](capturas/despues-2026-11-30-6109b47-registro-1440x900.png) |
| Checkout sin sesión (guard) | `/checkout` → `/` | [PNG](capturas/despues-2026-11-30-6109b47-checkout-sin-sesion-390x844.png) | [PNG](capturas/despues-2026-11-30-6109b47-checkout-sin-sesion-1440x900.png) |
| Pedidos sin sesión (guard) | `/pedidos` → `/` | [PNG](capturas/despues-2026-11-30-6109b47-pedidos-sin-sesion-390x844.png) | [PNG](capturas/despues-2026-11-30-6109b47-pedidos-sin-sesion-1440x900.png) |
| Soporte: foco visible por teclado | `/` + 3 × Tab | [PNG](capturas/despues-2026-11-30-6109b47-foco-teclado-390x844.png) | — |

Checkout y Pedidos producen **la misma pantalla de login** por diseño (`AuthGuard` guarda la ruta pendiente y abre el modal); se conservan ambas para probar que cada ruta se protege.

## 4. Antes vs después

Las capturas “antes” son las cinco de `G3-Chatbot-frontend/docs/visual-*.png`. Según git, su última modificación es el commit [`b01d76b`](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/commit/b01d76b) (2026-10-03) y ningún commit posterior las tocó; la fecha 2026-11-26 que cita #214 corresponde al corte documental, no al commit de las imágenes. Se enlazan al commit auditado para que el enlace sea estable:

| Pantalla | Antes | Después | Qué se ve |
|---|---|---|---|
| Home | [visual-home.png](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/6109b47/docs/visual-home.png) | [390](capturas/despues-2026-11-30-6109b47-home-390x844.png) · [1440](capturas/despues-2026-11-30-6109b47-home-1440x900.png) | Antes: banner “ENCUENTRA TU PRÓXIMA META” y tarjetas con datos de demo. Después: mismo esqueleto visual, pero el catálogo responde 503 (G6) y la pantalla muestra el **estado de error con “Reintentar”**. |
| Chat | [visual-chat.png](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/6109b47/docs/visual-chat.png) | [390](capturas/despues-2026-11-30-6109b47-chat-390x844.png) · [1440](capturas/despues-2026-11-30-6109b47-chat-1440x900.png) | Antes: respuesta con opciones y acciones. Después: mensaje del usuario y respuesta degradada (“No puedo consultar los productos…”), con `role="log"` y feedback accesible. |
| Carrito | [visual-carrito.png](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/6109b47/docs/visual-carrito.png) | [390](capturas/despues-2026-11-30-6109b47-carrito-390x844.png) · [1440](capturas/despues-2026-11-30-6109b47-carrito-1440x900.png) | Antes: carrito vacío con cupón, subtotal y “IR A PAGAR”. Después: vacío, sin cupón ni CTA de pago (no hay ítems que pagar). |
| Checkout | [visual-checkout.png](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/6109b47/docs/visual-checkout.png) | [390](capturas/despues-2026-11-30-6109b47-checkout-sin-sesion-390x844.png) · [1440](capturas/despues-2026-11-30-6109b47-checkout-sin-sesion-1440x900.png) | Antes: formulario completo con datos de demo. Después: **login requerido**, porque la pantalla exige sesión. |
| Pedidos | [visual-pedidos.png](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/blob/6109b47/docs/visual-pedidos.png) | [390](capturas/despues-2026-11-30-6109b47-pedidos-sin-sesion-390x844.png) · [1440](capturas/despues-2026-11-30-6109b47-pedidos-sin-sesion-1440x900.png) | Antes: historial con un pedido en camino. Después: **login requerido**. |
| Buscar chats | — (no existía captura) | [390](capturas/despues-2026-11-30-6109b47-buscar-390x844.png) · [1440](capturas/despues-2026-11-30-6109b47-buscar-1440x900.png) | Búsqueda sin resultados para un visitante anónimo. |
| Login / Registro | — (no existía captura) | [Login 390](capturas/despues-2026-11-30-6109b47-login-390x844.png) · [Registro 390](capturas/despues-2026-11-30-6109b47-registro-390x844.png) | Modal con dos pestañas, foco inicial en “Cerrar” y trampa de foco. |

**Honestidad sobre la comparación:** las capturas “antes” muestran el badge de desarrollo de Next.js (círculo “N” abajo a la izquierda) y datos de demo, así que **no son reproducibles 1:1 contra producción**. La comparación válida es de estructura y estados (banner, tarjetas, cabecera, modal), no de contenido: hoy G6 está caído y no hay productos reales que mostrar.

## 5. Reporte axe

Resumen completo y navegable: [`axe/axe-resumen.html`](axe/axe-resumen.html). Datos crudos: [`axe/`](axe/).

| Pantalla | Viewport | critical | serious | moderate | minor | Reglas |
|---|---|---:|---:|---:|---:|---|
| Home | 390 / 1440 | 0 | 0 | 1 | 0 | `page-has-heading-one` |
| Chat | 390 / 1440 | 0 | 0 | 1 | 0 | `page-has-heading-one` (+1 incomplete) |
| Chat error | 390 / 1440 | 0 | **1** | 1 | 0 | **`color-contrast`**, `page-has-heading-one` |
| Buscar | 390 / 1440 | 0 | 0 | 1 | 0 | `page-has-heading-one` |
| Carrito | 390 / 1440 | 0 | 0 | 1 | 0 | `page-has-heading-one` |
| Login | 390 / 1440 | 0 | 0 | 0 | 0 | 1 incomplete (`color-contrast`) |
| Registro | 390 / 1440 | 0 | 0 | 0 | 0 | 1 incomplete (`color-contrast`) |
| Checkout sin sesión | 390 / 1440 | 0 | 0 | 0 | 0 | 1 incomplete (`color-contrast`) |
| Pedidos sin sesión | 390 / 1440 | 0 | 0 | 0 | 0 | 1 incomplete (`color-contrast`) |
| **Total (18 corridas)** | | **0** | **2** | **10** | **0** | |

### 5.1 Defectos serious: 1 regla de axe y 2 en nodos que axe deja *incomplete*

1. **`color-contrast` en el título del estado de error del chat** (2 corridas, móvil y escritorio).
   `p.text-error-default` → `#e03131` sobre `#fff5f5` = **4,21:1**; el texto es 14 px en negrita (10,5 pt), no califica como “texto grande”, así que el mínimo es 4,5:1. **Falla WCAG 1.4.3.**
2. **`aria-prohibited-attr` (axe lo reporta como *incomplete*, verificado a mano)** en el feedback del chat: `<div aria-label="Calificar respuesta">` sin `role`. Un `div` con rol genérico no admite nombre accesible; el grupo de botones queda sin nombre anunciado. **Falla WCAG 4.1.2.** Confirmado en [`verificacion/verificacion-manual.json`](verificacion/verificacion-manual.json) (`chat_vivo.feedback`).
3. **Contraste del placeholder del login (axe lo deja *incomplete* por usar `oklab` con alfa)**: `::placeholder` compuesto sobre blanco = `rgb(141,139,136)` → **3,4:1**. **Falla WCAG 1.4.3.** Medición en [`verificacion/contraste.json`](verificacion/contraste.json).

El resto de nodos que axe marcó como incompletos (botón “ENTRAR”, enlace “Reenviar verificación”, pestañas del modal) **sí cumplen** al medirlos a mano: 5,82:1, 8,18:1, 16,25:1 y 6,8:1.

### 5.2 moderate

- `page-has-heading-one` en Home, Chat, Buscar, Carrito y el error de chat: la app usa `h2` para los títulos de pantalla y **no hay `h1`**. Es regla *best-practice*, no requisito AA, pero deja el esquema del documento sin encabezado principal.

## 6. Checklist WCAG 2.2 AA

Verificación con Playwright sobre el despliegue (no solo lectura de código). Datos crudos: [`verificacion/verificacion-manual.json`](verificacion/verificacion-manual.json).

| Criterio | Cómo se comprobó | Resultado |
|---|---|---|
| 1.3.1 Información y relaciones | DOM: `header` y `main` nativos, títulos con `h2`, modal con `role="dialog"` + `aria-modal="true"` + `aria-labelledby="auth-modal-titulo"`; axe sin violaciones con etiqueta WCAG (la única de estructura es `page-has-heading-one`, best-practice) | ✅ Pasa, con la reserva del `h1` ausente |
| 1.4.3 Contraste (texto) | axe + medición manual de nodos incompletos | ❌ **Falla**: error del chat 4,21:1 y placeholder del login 3,4:1 |
| 1.4.10 Reflow (320 px) | viewport 320 × 640, `scrollWidth` vs `innerWidth` | ✅ Pasa (320 = 320, sin scroll horizontal) |
| 1.4.11 Contraste de elementos no textuales | — | ⚠️ **No verificado**: no se midió borde de inputs ni anillo de foco contra el fondo |
| 2.1.1 Teclado | 14 pulsaciones de Tab en Home; `select` y `input` operables | ✅ Pasa (12 paradas, todas alcanzables; el ciclo termina en `body`) |
| 2.1.2 Sin trampa de teclado | 16 Tab dentro del modal + Escape | ✅ Pasa: el foco no sale del diálogo y Escape lo cierra. El foco vuelve a `<body>`, no al disparador (recomendación del patrón APG, no requisito AA) |
| 2.4.3 Orden de foco | secuencia de Tab registrada | ✅ Pasa: cabecera → contenido → compositor del chat |
| 2.4.7 Foco visible | `outline`/`box-shadow` calculados en cada parada | ✅ Pasa: `outline: 3px solid #4361ee` en todas las paradas |
| 2.4.11 Foco no oscurecido | — | ⚠️ **No verificado**: el compositor del chat es fijo y podría tapar un elemento enfocado al hacer scroll |
| 2.5.8 Tamaño del objetivo | medición de todos los `a/button/input/select` a 390 px | ✅ Pasa con excepciones: “Ver todo” (49×18, objetivo más cercano a 52 px) y “Política de privacidad” (121×15, enlace en línea) cumplen por la excepción de espaciado/en línea. Quedan **por debajo del umbral interno de 44 px** en alto |
| 3.3.1/3.3.2 Errores y etiquetas | axe sin reglas `label`/`form-field-multiple-labels` incumplidas + `aria-label` “Correo” y “Contraseña” en el DOM | ✅ Pasa |
| 4.1.2 Nombre, rol, valor | axe + inspección del nodo | ❌ **Falla**: `div[aria-label="Calificar respuesta"]` sin rol |
| 4.1.3 Mensajes de estado | `role="log"` + `aria-live="polite"` + `aria-relevant="additions"`; `role="status"` “Escribiendo.”; el log crece al responder | ✅ Pasa (fix de #211 verificado en producción) |
| 2.3.3 / `prefers-reduced-motion` | `reducedMotion: "reduce"` y `animation-name` calculado | ⚠️ **Parcial**: `.shimmer`, `.screen-enter`, `.msg-in`, `.sheet`, `.pop-in`, etc. se desactivan, pero **`.tdot` (puntos de “Escribiendo”) sigue con `typing-dot` infinito** |
| 3.1.1 Idioma | `html lang="es"` | ✅ Pasa |

**Firmado por:** agente de evidencia (#214), con datos reproducibles en este directorio. La revisión humana del PR sigue pendiente.

## 7. Limitaciones

1. **G6 Productos caído (catálogo 503).** `GET /api/v1/catalogo/productos` y `/promociones` responden `503 SERVICIO_NO_DISPONIBLE` (ver [`verificacion/captura-log.json`](verificacion/captura-log.json)). Consecuencias visibles y **no ocultadas**: Home muestra “El catálogo no está disponible ahora…”; el chat responde “No puedo consultar los productos en este momento…”; el carrito está vacío porque no se puede agregar nada; el “después” no se puede comparar con el “antes” en contenido de producto.
2. **Checkout y Pedidos requieren sesión.** Se captura el estado de login, no la pantalla autenticada. La auditoría axe de esas dos pantallas queda pendiente.
3. **Carrito con ítems no auditado.** Sin catálogo no hay forma de llenarlo; los contrastes y targets del carrito con líneas, cupón y total siguen sin verificar en esta versión.
4. **Lector de pantalla real no probado.** Se verificó el Árbol de Accesibilidad vía ARIA/axe, no con NVDA, VoiceOver ni TalkBack. El anuncio “una sola vez” de `role="log"` no se puede garantizar sin un lector real.
5. **2.4.11 y 1.4.11 sin medir** (ver checklist).
6. **La búsqueda puede quedarse cargando.** En 2 de 6 corridas, `/buscar?q=…` mantuvo “Buscando conversaciones…” más de 25 s; al reenviar la búsqueda resolvió con 200. No hay timeout ni estado de error visible para el usuario.
7. **Observación visual, no WCAG:** a 390 px el título “BUSCAR CHATS” queda pegado al botón “INICIAR SESIÓN” (la “S” final toca el borde del botón). A 1440 px no ocurre.

## 8. Cómo reproducir

1. `npx playwright install chromium` en un directorio temporal con `playwright@1.65.1` y `@axe-core/playwright@4.11.0`.
2. Abrir `https://g3-chatbot-frontend.vercel.app/` con viewport 390×844 y 1440×900, `locale=es-PE`.
3. Para el chat: “Abrir menú” → “Nuevo chat”, enviar un mensaje y esperar la respuesta; para Checkout/Pedidos: navegar a `/checkout` y `/pedidos` sin sesión.
4. `new AxeBuilder({ page }).withTags(["wcag2a","wcag2aa","wcag21a","wcag21aa","wcag22aa","best-practice"]).analyze()` en cada estado y guardar el JSON.

## 9. Conclusión

La evidencia que faltaba ya está: **19 PNG** (18 de pantalla con fecha y commit, más 1 de foco), comparación con las cinco capturas previas, 18 corridas de axe y un checklist WCAG 2.2 AA verificado en el navegador. De los tres fixes, dos se comprueban en el despliegue (foco del modal y `role="log"` del chat) y el tercero también: el estado persistido ya no incluye `cliente` ni `ultimoPedido`.

No se puede declarar “accesibilidad AA” todavía: hay **dos fallos de contraste** (error del chat y placeholder del login), **un `aria-label` sin rol** en el feedback del chat y **un gap de `prefers-reduced-motion`** en los puntos de escritura. Son correcciones pequeñas y localizadas; con ellas y con G6 recuperado, el criterio de UI/UX del Hito 6 pasa de “Parcial” a “Cumple”.
