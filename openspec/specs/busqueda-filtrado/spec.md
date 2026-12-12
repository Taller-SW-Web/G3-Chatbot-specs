# Búsqueda y filtrado de productos

> Origen: SPEC-06 · Grupo: Descubrimiento · Requiere sesión: No · Depende de: [`motor-conversacion`](../motor-conversacion/spec.md) (SPEC-05), [`tarjetas-detalle-producto`](../tarjetas-detalle-producto/spec.md) (SPEC-09), Productos (SPEC-003, 004, 008, 011 y 013 de Productos)

## Responsables

- **Sonny:** `ProductsClient`, `GestionarCatalogo` (búsqueda y filtros) y mock de Productos.
- **Alonso:** herramienta de búsqueda.
- **Nikol (QA):** casos de prueba a partir de los escenarios, pruebas E2E si el flujo es crítico y validación contra la definición de terminado.

## Purpose

Traducir la petición del cliente en filtros de catálogo válidos y devolver los productos activos que la cumplen, con su precio vigente para el canal Chatbot.

## Contexto

El cliente describe lo que busca en lenguaje natural mezclando criterios: categoría ("zapatillas", "polos", "pelotas"), marca, rango de precio en soles, talla, color o deporte. Productos y Ofertas es el dueño del catálogo, solo expone a los canales productos en estado `ACTIVO` y entrega los precios por canal a través de Pricing.

Las categorías y marcas del LLM ("Nike", "nike", "Naik") deben normalizarse contra los catálogos oficiales antes de consultar.

## Alcance

Incluye:
- Extracción de filtros por el LLM: `q` (texto libre), `categoria`, `marca`, `precioMin`, `precioMax`, `soloOfertas` y `orden`, con el conjunto cerrado `relevancia | precio_asc | precio_desc | nombre_asc | nombre_desc` (`relevancia` por defecto). Talla y color viajan en `q` solo como ayuda y se confirman en el detalle. `soloOfertas` lo resuelve el BFF con el `precio_oferta` vigente, porque Productos no ofrece ese filtro, ni filtros por variante (A16).
- Normalización de la categoría y la marca contra los catálogos de Productos (cacheados).
- Consulta paginada (10 por página) y presentación en carrusel (SPEC-09).
- Refinamiento conversacional ("más baratas", "solo Adidas", "en rojo").
- Chips de filtros aplicados, editables desde la UI.
- Manejo de búsquedas sin resultados.
- Traducción de alias de vocabulario de búsqueda (`correr`/`trotar` → `running`) antes de consultar Productos, limitada a la tabla versionada; no es un sinónimo de categoría.

### Fuera de alcance

- Búsqueda por similitud visual (comparar imágenes o usar embeddings de imagen). Un cliente que adjunta una imagen al chat y pide algo parecido queda cubierto por [`adjuntos-imagenes-chat`](../adjuntos-imagenes-chat/spec.md) (SPEC-23): el LLM interpreta la imagen, la convierte en criterios de texto (categoría, marca, color, uso) y usa la búsqueda de esta spec, sin cambios en sus filtros.
- Filtros por características técnicas avanzadas (drop, peso de la zapatilla, etc.) mientras Productos no exponga la búsqueda por características.
- Búsqueda semántica con embeddings propios: se usa la búsqueda de Productos.

## Requirements

### Requirement: Búsqueda con filtros combinados
El sistema DEBE (SHALL) convertir la petición en los filtros que admite `GET /api/v1/productos` (`q`, `categoriaId`, `marcaId`, `precioMin`, `precioMax`, `orden`, `canal=CHATBOT`, `pagina`, `tamanio`) y devolverlos con su precio vigente obtenido de `GET /api/v1/precios`. `orden` es un conjunto cerrado: `relevancia` (por defecto), `precio_asc`, `precio_desc`, `nombre_asc` y `nombre_desc`; cualquier otro valor responde `400 VALIDACION`. Productos no filtra por talla, color ni otros atributos, y `q` no garantiza coincidencias en atributos o variantes (respuesta de Productos, 15/10). Esos criterios viajan en `q` solo como ayuda, sin prometer que filtren, y se confirman en el detalle del producto. Productos comprometió filtros estructurados de variantes para una etapa posterior; cuando estén publicados en su OpenAPI se reemplaza este comportamiento.

*Trazabilidad: SPEC-06 · Requisito 1.*

#### Scenario: Categoría, marca y precio máximo
- **DADO** el catálogo con zapatillas Adidas de S/ 199, 289 y 459
- **CUANDO** el cliente escribe "zapatillas adidas de menos de 300 soles"
- **ENTONCES** se consulta con `categoriaId` de zapatillas, `marcaId` de Adidas y `precioMax=300`, y el carrusel muestra solo las de S/ 199 y 289

#### Scenario: Rango de precios en lenguaje coloquial
- **DADO** el mensaje "algo entre 50 y 100 lucas"
- **CUANDO** se interpreta
- **ENTONCES** se aplican `precioMin=50` y `precioMax=100` en PEN

#### Scenario: Precio único aproximado
- **DADO** el mensaje "zapatillas de 400 soles"
- **CUANDO** no dice "hasta", "máximo" ni "exactamente"
- **ENTONCES** se interpreta como un rango aproximado de ±10% (360–440), se ordenan los resultados por cercanía a 400 y se ofrece ampliar el rango
- **Y** si dice "exactamente 400", se consulta el rango exacto 400–400

#### Scenario: Talla o color como texto libre
- **DADO** el mensaje "zapatillas Nike rojas"
- **CUANDO** se interpreta
- **ENTONCES** la marca se resuelve a `marcaId` y "rojas" viaja en `q` como ayuda; el asistente no afirma que todos los resultados sean rojos, y el color o la talla exactos se confirman en el detalle del producto (SPEC-09), donde se informa si la variante no existe

#### Scenario: Solo productos activos
- **DADO** un producto en `BORRADOR` o `INACTIVO` que coincide con los filtros
- **CUANDO** se busca con `canal=CHATBOT`
- **ENTONCES** no aparece en los resultados, porque el catálogo solo devuelve lo elegible para el canal; el chatbot no amplía la visibilidad con el filtro `estado`

#### Scenario: Precio y disponibilidad de las tarjetas
- **DADO** una página de resultados
- **CUANDO** se arma el carrusel
- **ENTONCES** los SKU se obtienen de `sku_base` o, si el producto `tiene_variantes`, del detalle `GET /api/v1/productos/{productoId}` (no hay endpoint masivo de detalles), y se consultan el precio (`GET /api/v1/precios?skus=&canal=CHATBOT`) y la disponibilidad (`GET /api/v1/inventario/disponibilidad/comercial`) en llamadas por lotes de hasta 100 SKU, porque la búsqueda no devuelve precio ni stock

#### Scenario: Orden por precio ascendente
- **DADO** una búsqueda con resultados de S/ 199, 289 y 459
- **CUANDO** el cliente pide "de menor a mayor precio" (`orden=precio_asc`)
- **ENTONCES** el carrusel muestra primero S/ 199, luego S/ 289 y luego S/ 459; si Productos aún no expone orden por precio (A16), el BFF ordena la página enriquecida con Pricing y el resultado se presenta como orden de la página, sin prometer un orden global entre páginas

#### Scenario: Orden por nombre
- **DADO** una búsqueda con varios productos
- **CUANDO** el cliente pide "orden alfabético" (`orden=nombre_asc`)
- **ENTONCES** el BFF envía `orden=NOMBRE_ASC` a Productos y el carrusel respeta ese orden; `nombre_desc` hace lo propio

#### Scenario: Orden por defecto
- **DADO** una búsqueda sin `orden`
- **CUANDO** se consulta
- **ENTONCES** se usa `relevancia` y se conserva el orden de Productos

#### Scenario: Orden inválido
- **DADO** `orden=barato`
- **CUANDO** se consulta
- **ENTONCES** se responde `400 VALIDACION` y no se llama a Productos con un valor fuera del conjunto

#### Scenario: Sin caché contractual
- **DADO** que Productos aún no publica una pauta de caché ni de concurrencia
- **CUANDO** se consulta precio, stock o detalle
- **ENTONCES** los resultados solo se reutilizan dentro del mismo turno, sin TTL propio, hasta que Productos publique su recomendación

### Requirement: Normalización de categoría y marca
El sistema DEBE (SHALL) mapear los términos del cliente a categorías y marcas existentes, incluyendo sinónimos locales, y preguntar cuando no haya coincidencia confiable.

*Trazabilidad: SPEC-06 · Requisito 2.*

#### Scenario: Sinónimo peruano
- **DADO** el término "chimpunes"
- **CUANDO** se normaliza
- **ENTONCES** se mapea a la categoría canónica más cercana de G6 (`Calzado` > `Fútbol` para `chimpunes`, `tachos` y `zapatillas de fulbito`; `Ropa` para `polo` y `buzo`) mediante `DEFAULT_SYNONYMS`; `Calzado de fútbol sala`, `camiseta` y `conjunto deportivo` no existen hoy en la taxonomía de G6 y no se inventan: cuando G6 publique esas categorías, se actualiza la tabla.

#### Scenario: Alias de vocabulario de búsqueda
- **DADO** el mensaje "zapatillas para correr"
- **CUANDO** se normaliza
- **ENTONCES** `correr`/`trotar` se traducen a `running` antes de enviar `q` a Productos; solo se usan los alias de `SEARCH_ALIASES` (`correr`, `trotar` → `running`) y un término fuera de la tabla se deja tal cual, sin inventar traducciones. No cambia la categoría ni sustituye a `DEFAULT_SYNONYMS`.

#### Scenario: Marca mal escrita
- **DADO** "naik"
- **CUANDO** se normaliza
- **ENTONCES** se aplica `Nike` si la similitud es ≥ 0,8; si hay dos candidatas cercanas, se pregunta "¿Te refieres a X o a Y?"

#### Scenario: Marca que no existe en el catálogo
- **DADO** una marca que no vende la tienda
- **CUANDO** se busca
- **ENTONCES** se informa "No trabajamos la marca X" y se ofrecen las marcas disponibles globales (máx. 6 chips), porque `GET /marcas` de G6 aún no expone la relación marca↔categoría; cuando G6 la publique, se filtran por la categoría consultada.

### Requirement: Refinamiento conversacional
El sistema DEBE (SHALL) mantener los filtros vigentes en `conversation.context.filtrosVigentes` y aplicar cambios incrementales.

*Trazabilidad: SPEC-06 · Requisito 3.*

#### Scenario: Refinar por precio
- **DADO** una búsqueda previa de "zapatillas Nike running"
- **CUANDO** el cliente escribe "más baratas"
- **ENTONCES** se conservan los filtros, se aplica `precioMax` al percentil 50 de los precios de los resultados previos y se ordena con `orden=precio_asc`; si Productos no expone orden por precio (A16), el BFF ordena la página enriquecida y lo indica sin prometer un orden global

#### Scenario: Nueva búsqueda sin relación
- **DADO** filtros vigentes de zapatillas
- **CUANDO** el cliente pide "pelotas de vóley"
- **ENTONCES** los filtros previos se descartan y se inicia una búsqueda nueva

#### Scenario: Editar un filtro desde los chips
- **DADO** el chip "Marca: Nike" en la cabecera del carrusel
- **CUANDO** el cliente lo quita
- **ENTONCES** se repite la búsqueda sin ese filtro mediante una acción directa (sin LLM)

### Requirement: Paginación y resultados vacíos
El sistema DEBE (SHALL) mostrar hasta 10 productos por carrusel, permitir cargar más y manejar la ausencia de resultados.

El bloque `CARRUSEL_PRODUCTOS` DEBE incluir en `datos`, además de `productos` y `partial`:
- `total` (entero): total de coincidencias reportado por Productos para los filtros aplicados. Si la respuesta es parcial, refleja solo lo consultado y el bloque se marca `partial: true`; no se promete un total global.
- `siguiente` (objeto o `null`): payload exacto para la acción `BUSCAR_PAGINA` con `pagina`, `q`, `categoriaId`, `marcaId`, `precioMin`, `precioMax`, `orden` y `soloOfertas`; `null` si no hay más páginas.
- `variant` (texto, opcional): `"alternativas"` cuando el bloque proviene del reintento de alternativas cercanas de este requisito; en una búsqueda normal el campo se omite.

El frontend NO DEBE calcular el total ni reconstruir filtros: muestra "Mostrando {productos.length} de {total}" y "Ver más" solo cuando `siguiente` no es `null`, y envía `siguiente` tal cual a `BUSCAR_PAGINA`.

*Trazabilidad: SPEC-06 · Requisito 4; SPEC-09 · Requisito 1.*

#### Scenario: Más de 10 resultados
- **DADO** 34 resultados
- **CUANDO** se muestra el carrusel
- **ENTONCES** aparecen 10 tarjetas con el texto "Mostrando 10 de 34", `datos.total=34` y `datos.siguiente` con la página 2 y los filtros normalizados; el botón "Ver más" envía `siguiente` a `BUSCAR_PAGINA` y trae la página siguiente

#### Scenario: Sin resultados
- **DADO** filtros sin coincidencias y sin alternativas cercanas: no hay categoría para reintentar, o el reintento por categoría y precio tampoco devuelve productos
- **CUANDO** se busca
- **ENTONCES** se responde "No encontré productos con esos filtros" y el resultado incluye un bloque `ACCIONES_RAPIDAS` con hasta 3 sugerencias para relajar el filtro más restrictivo (por ejemplo, `BUSCAR_PRODUCTOS` sin `precioMax` o sin `marca`); las acciones usan filtros normalizados y no inventan opciones

#### Scenario: Alternativas cercanas sin coincidencias exactas
- **DADO** una búsqueda con categoría y, si los hay, marca, precio u ofertas que no devuelve coincidencias, por ejemplo "zapatillas Puma de menos de 300 soles" sin zapatillas Puma en el catálogo
- **CUANDO** se busca
- **ENTONCES** el backend hace un único reintento que conserva `categoriaId`, `precioMin`, `precioMax`, `soloOfertas` y `orden`, y descarta `marcaId`, `uso` y el texto libre `q` (por donde viajan la talla y el color solo como ayuda, Req. 1); si el reintento devuelve productos, se responde "No encontré coincidencias con esos filtros; te muestro opciones cercanas" con un `CARRUSEL_PRODUCTOS` que lleva `datos.variant = "alternativas"`, `datos.total` igual a las alternativas de esa única página y `datos.siguiente = null`, y se conserva el bloque `ACCIONES_RAPIDAS` de relajación; el asistente no presenta las alternativas como coincidencia exacta ni afirma que cumplen la marca, talla, color o uso pedidos

**Precedencia frente a "Sin resultados".** Este escenario gana cuando la búsqueda tiene categoría y el reintento devuelve al menos un producto: en ese caso no se responde "No encontré productos con esos filtros". "Sin resultados" aplica solo cuando no hay categoría para reintentar o cuando el reintento tampoco devuelve productos. Si el reintento falla por timeout o `5xx`, se aplica el escenario "Productos no responde" de la tolerancia a fallos.

#### Scenario: Resultado parcial
- **DADO** que Productos no responde para una parte de los datos
- **CUANDO** se arma el bloque
- **ENTONCES** `partial=true`, `total` refleja solo lo consultado, se muestra el aviso de resultado parcial y no se promete un total global

### Requirement: Tolerancia a fallos de Productos
El sistema DEBE (SHALL) informar cuando el catálogo no está disponible, sin mostrar datos obsoletos como si estuvieran vigentes.

*Trazabilidad: SPEC-06 · Requisito 5.*

#### Scenario: Productos no responde
- **DADO** que Productos excede 4 s o responde `5xx`
- **CUANDO** se busca
- **ENTONCES** se responde "No puedo consultar el catálogo en este momento, intenta en unos minutos" y se ofrece reintentar

#### Scenario: Catálogo de categorías o marcas no disponible
- **DADO** que falla la carga de categorías o marcas y existe una caché de menos de 24 h
- **CUANDO** se normaliza
- **ENTONCES** se usa la caché; sin caché, se busca solo por texto libre `q`

## Requisitos no funcionales

- **Rendimiento:** búsqueda (excluido el LLM) en p95 ≤ 800 ms. Caché de categorías y marcas de 10 min. Los resultados de búsqueda no se cachean más de 60 s y los precios nunca más de 60 s.
- **Orden:** `relevancia` es el valor por defecto; `nombre_asc`/`nombre_desc` se delegan a Productos (`NOMBRE_ASC`/`NOMBRE_DESC`). Mientras Productos no exponga orden por precio (A16), `precio_asc`/`precio_desc` se aplican en el BFF sobre la página ya enriquecida con Pricing; el orden es de la página, no global, y la UI no debe prometer lo contrario. Supuesto explícito: cuando Productos publique `PRECIO_ASC`/`PRECIO_DESC`, el BFF delega y desaparece la limitación.
- **Consistencia:** el precio mostrado es el de Pricing para el canal `CHATBOT`; si Productos no devuelve precio para un SKU, el producto se muestra como "Precio no disponible" y no se puede agregar.
- **Escalabilidad:** el diccionario de sinónimos vive versionado en `ProductNormalizer.DEFAULT_SYNONYMS` y la tabla de alias en `ProductNormalizer.SEARCH_ALIASES` (código del módulo `mod-catalog`); las categorías y marcas se cargan de los catálogos de Productos y se cachean. La taxonomía canónica es la de G6 (`Calzado` > `Fútbol`/`Running`, `Ropa`, `Equipamiento y Accesorios`); `GET /marcas` es global hasta que G6 publique la relación marca↔categoría.

## Criterio de completitud

La capacidad se considera correctamente implementada cuando:
- Todos los requisitos están implementados.
- Todos los escenarios definidos se cumplen.
- Los requisitos no funcionales aplicables se cumplen.
- No se han incorporado funcionalidades fuera del alcance.

## Decisiones

- **D7 — Orden de búsqueda (auditoría §4).** `orden` deja de ser un parámetro ignorado y pasa a un conjunto cerrado: `relevancia | precio_asc | precio_desc | nombre_asc | nombre_desc`, con `relevancia` por defecto y `400 VALIDACION` para valores fuera del conjunto. **Aprobada:** 2026-11-21. **Estado:** Implementado (2026-11-21); código mergeado en backend #141 (`b75fbea6`) y frontend #109 (`7432d463`). **Auditoría:** [auditoría de specs 2026-11](../../../docs/auditoria-specs-2026-11.md).
- **D8 — Alias de búsqueda, taxonomía G6 y paginación (2026-11-27).** `SEARCH_ALIASES` solo traduce `correr`/`trotar` → `running`; `CARRUSEL_PRODUCTOS.datos` expone `total` y `siguiente`; la taxonomía canónica es la de G6 (`Calzado` > `Fútbol`/`Running`, `Ropa`, `Equipamiento y Accesorios`) y los chips de marca son globales hasta que G6 publique la relación marca↔categoría. **Aprobada:** 2026-11-27. **Issues:** #122, #125, #126.
- **D9 — Alternativas cercanas en la búsqueda (2026-12-10).** Una búsqueda con categoría que no devuelve coincidencias hace un único reintento que conserva `categoriaId`, `precioMin`/`precioMax`, `soloOfertas` y `orden`, y descarta la marca, `uso` y el texto libre `q`; la talla y el color no son filtros ni condición del reintento (Req. 1): viajan en `q` como ayuda y se pierden con él, así que las alternativas no tienen que compartir la variante pedida. Si el reintento devuelve productos, el bloque `CARRUSEL_PRODUCTOS` lleva `datos.variant = "alternativas"`, `datos.total` de esa única página y `datos.siguiente = null`, el texto aclara que son opciones cercanas y `filtrosVigentes` conserva los filtros originales para los chips de relajación; si no devuelve productos, aplica "Sin resultados". El frontend no agrega componentes: `ProductCarousel` pinta el bloque y `variant` es informativo. **Estado:** propuesta en el PR #179; se aplica al mergear. **Issues:** backend #332. **Implementación:** backend #350.
