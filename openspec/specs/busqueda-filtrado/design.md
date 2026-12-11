# Diseño: Búsqueda y filtrado de productos

> Origen: SPEC-06 · Especificación de comportamiento: [`spec.md`](spec.md) · Decisión: [D7](../../../docs/auditoria-specs-2026-11.md)

## Integraciones

| Módulo | Endpoint | Estado |
|---|---|---|
| Productos | `GET /productos?q=&categoriaId=&marcaId=&canal=CHATBOT&pagina=&tamanio=&precioMin=&precioMax=&orden=` (`orden`: `NOMBRE_ASC`, `NOMBRE_DESC`). El chatbot no envía `estado`: es un filtro de backoffice y una identidad de canal no puede usarlo (A17) | 🟡 A5 · scopes `catalogo:leer` pendientes |
| Propio | `GET /api/v1/catalogo/productos?orden=relevancia\|precio_asc\|precio_desc\|nombre_asc\|nombre_desc` | ✅ Implementado (D7, 2026-11-21; backend #141 · `b75fbea6`) |

🧩 **Mapeo de `orden` (D7).** El contrato del chatbot usa minúsculas con guion bajo; hacia Productos se traduce así: `relevancia` → sin `orden` (orden natural de Productos), `nombre_asc` → `NOMBRE_ASC`, `nombre_desc` → `NOMBRE_DESC`. `precio_asc` y `precio_desc` no tienen equivalente en Productos (A16): el BFF enriquece la página con `GET /precios` y la ordena en memoria. Supuesto explícito: ese orden es de la página, no global; cuando Productos publique `PRECIO_ASC`/`PRECIO_DESC`, se delega y se elimina la nota. Un valor fuera del conjunto responde `400 VALIDACION` antes de llamar a Productos.
| Productos | `GET /categorias` · `GET /marcas` | 🟡 A5 · scopes pendientes |
| Productos | `GET /precios?skus=&canal=CHATBOT` (la búsqueda no trae precio) | 🟡 A5 · scopes pendientes |
| Productos | `GET /inventario/disponibilidad/comercial?skus=&canal=CHATBOT` (la búsqueda no trae disponibilidad) | 🟡 A5 · scopes pendientes |

🧩 El contrato real devuelve un contenedor paginado `{ items, pagina, tamanio, total }`; no es `productos` ni `tamaño`. Cada item trae `product_id`, `name`, `description` (nulable), `marca_id`, `categoria_id`, `tiene_variantes`, `sku_base` (nulable), `images` y `attributes`; **no** trae precio ni disponibilidad. Productos no filtra por talla, color ni ofertas, y solo ordena por nombre. Productos confirmó (A16) que no hay endpoint masivo de detalle: los SKU de productos con variantes solo vienen en `GET /productos/{id}`, así que el BFF consulta el detalle (hasta 10 llamadas por página) y agrupa los SKU en consultas de hasta 100. No hay TTL de caché contractual: los resultados solo se reutilizan dentro del turno. 🧩 Pendiente de Productos (etapa posterior): filtros de variantes, como talla y color.

## Frontend

| Componente | Responsabilidad |
|---|---|
| `ProductCarousel` (SPEC-09) | Muestra los resultados. |
| `AppliedFiltersBar` | Chips de los filtros aplicados, con acción de quitar cada uno. |
| `LoadMoreButton` | Envía `CARRUSEL_PRODUCTOS.datos.siguiente` a la acción `BUSCAR_PAGINA`; no reconstruye filtros. |
| `EmptyResults` | Mensaje y hasta 3 acciones de `ACCIONES_RAPIDAS` para relajar el filtro más restrictivo. |
| `NearbyAlternatives` | Sin coincidencias con categoría y marca, talla o color: una sola búsqueda adicional que conserva categoría y precio y quita marca, talla y color; sus productos van en `CARRUSEL_PRODUCTOS` con `datos.variant = "alternativas"`, junto con las acciones de relajación. |

## Backend

| Componente | Responsabilidad |
|---|---|
| Herramienta `buscar_productos` | Esquema real `{q?, categoria?, marca?, talla?, color?, soloOfertas?, orden?: "relevancia" \| "precio_asc" \| "precio_desc" \| "nombre_asc" \| "nombre_desc", precioMin?, precioMax?, pagina?, tamanio?, canal?, estado?}`; `categoria` y `marca` son nombres que el normalizador convierte a `categoriaId`/`marcaId` antes de llamar a Productos. |
| `CatalogoService.buscar()` | Normaliza, consulta, mapea a `ProductoResumen`, aplica el orden solicitado y guarda `ultimoCarrusel` y `filtrosVigentes`. Construye `CARRUSEL_PRODUCTOS.datos.total` y `datos.siguiente` (página + filtros normalizados) para que el frontend no reconstruya el contrato. |
| `OrdenadorResultados` | Traduce `orden` al parámetro de Productos o, para precio, ordena la página enriquecida; valida el conjunto cerrado y responde `400 VALIDACION` si no pertenece. |
| `Normalizador` | `DEFAULT_SYNONYMS` para categorías, `SEARCH_ALIASES` (`correr`/`trotar` → `running`) para vocabulario de búsqueda, similitud con `SequenceMatcher` (corte 0.8) y caché de categorías y marcas. La taxonomía canónica es la de G6 (`Calzado` > `Fútbol`/`Running`, `Ropa`, `Equipamiento y Accesorios`); no inventa categorías ausentes. |
| `ProductsClient` | httpx con timeout de 4 s y token de servicio si Productos lo requiere. |
| `GET /api/v1/catalogo/productos` | Misma búsqueda para las acciones directas. |

> **Taxonomía G6 (2026-11-27):** `GET /categorias` expone `Calzado` con subcategorías `Fútbol` y `Running`, más `Ropa` y `Equipamiento y Accesorios`. `Conjunto deportivo`, `Calzado de fútbol sala` y `Camisetas y Tops` no existen hoy; los sinónimos se mapean a la categoría real más cercana. `GET /marcas` no expone la relación marca↔categoría, así que los chips de marca son globales (máx. 6) hasta que G6 la publique.

## Desglose para issues

- [ ] `[INT]` Acordar con Productos el endpoint real de búsqueda, filtros y scopes pendientes (`catalogo:leer`)
- [ ] `[BE]` `ProductsClient` (búsqueda, categorías, marcas y precios) más un mock con datos semilla
- [ ] `[BE]` `Normalizador` con `sinonimos.yaml` y fuzzy match
- [ ] `[BE]` Herramienta `buscar_productos` y `CatalogoService.buscar`
- [ ] `[BE]` Endpoint `GET /catalogo/productos` y acción `BUSCAR_PAGINA`
- [ ] `[BE]` `CARRUSEL_PRODUCTOS.datos.total`/`siguiente` y `ACCIONES_RAPIDAS` para resultados vacíos
- [ ] `[FE]` `AppliedFiltersBar`, `LoadMoreButton` y `EmptyResults`
- [ ] `[QA]` Frases de búsqueda en el conjunto de evaluación (≥ 30) y pruebas de todos los escenarios
