# Evidencia del Hito 1 — Definición, arquitectura, SDD y wireframes

> **Fecha de corte:** 2026-11-29 (UTC).
> **Rama:** `development`; `main` es un placeholder de un commit con solo `README.md`.
> **Objetivo:** empaquetar la evidencia del Hito 1 (25 %) y separar lo que existe de lo que no tiene artefacto verificable.

## 1. Veredicto

| Criterio | Estado | Evidencia | Brecha |
|---|---|---|---|
| Arquitectura del módulo preliminar | **Cumple** | `README.md` §1 (vista fase 0), `docs/arquitectura/c4.md`, ADR-0001…0018, commit `d7a65c1`; el corte vigente es ADR-0025 | Falta decidir el estado de ADR-0018 y empaquetar la evidencia en este documento |
| Funcionalidades identificadas y distribuidas | **Parcial** | 24 specs con `## Responsables` (23 completas), `docs/producto/epicas.md`, `trazabilidad.md`, planes `hito-2/3/4/5.md` | SPEC-24 conserva tres `[completar]`; no hay matriz H1 “funcionalidad → integrante” |
| Especificaciones SDD | **Cumple en contenido / Parcial en evidencia** | 24 specs, **124 requisitos**, **467 escenarios**; `openspec validate --specs` 24/24; 24 `design.md` | `README` y `trazabilidad` dicen 123/449; `uso-ia.md` usaba `--strict`, que falla 24/24 |
| Diseño de wireframes | **Parcial (inventario + ausencia declarada)** | [`docs/wireframes/README.md`](wireframes/README.md): 9 pantallas, enlace a Figma y declaración de ausencia con responsables; `README.md` ya enlaza el inventario | No hay PNG/PDF versionados; el archivo Figma requiere cuenta del equipo |

## 2. Arquitectura preliminar

Evidencia:

- `README.md` §1: frontend Next.js hexagonal, backend FastAPI hexagonal, 8 casos de uso, stack y principios. La vista de fase 0 se conserva explícitamente como histórica.
- `docs/arquitectura/c4.md`: niveles 1 (contexto), 2 (contenedores), 3 (componentes), entorno de desarrollo y despliegue.
- `docs/arquitectura/adr/`: ADR-0001 a ADR-0018 (septiembre de 2026); el corte vigente es ADR-0025 (monolito modular por capacidad).
- `docs/arquitectura/modularizacion.md`: DAG de los 8 módulos y fronteras.

**Estado de ADR:** hay 33 ADR; el índice de `docs/arquitectura/README.md` debe actualizarse (31 aceptadas, 1 reemplazada, 1 propuesta). ADR-0018 sigue en “Propuesta” y debe marcarse como reemplazada por ADR-0025 o aceptada como vista histórica.

## 3. Funcionalidades y responsables

Fuente principal: `## Responsables` de cada `spec.md` y la matriz de `docs/producto/trazabilidad.md`.

| Capacidad / grupo | Specs | Responsable principal (según specs/planes) |
|---|---|---|
| Registro, verificación y sesión | SPEC-01…04 | Sebastian / Diego |
| Catálogo, búsqueda, detalle, ofertas | SPEC-06…10 | Sonny |
| Carrito y cupones | SPEC-10, 11, 13 | David |
| Envío y checkout | SPEC-12, 14, 15 | David / Diego |
| Pedidos y notificaciones | SPEC-15…18 | Sonny / Mathias |
| Postventa | SPEC-19…22 | Mathias / Sonny |
| Chat y adjuntos | SPEC-05, 23 | Mathias / Alonso / Nikol |
| Retroalimentación | SPEC-24 | **Pendiente de completar en la spec** |

Regla: esta tabla es un resumen de presentación; la fuente de verdad es el `## Responsables` de cada spec. SPEC-24 debe completarse antes de usar esta matriz como evidencia definitiva.

## 4. SDD

- 24 capacidades en `openspec/specs/`; cada una con `spec.md` (requisitos y escenarios) y `design.md` (integraciones, frontend, backend y desglose).
- Conteo al corte: **124 requisitos** (`### Requirement:`) y **467 escenarios** (`#### Scenario:`).
- Validación: `npx @fission-ai/openspec@2.2.0 validate --specs` → **24 passed, 0 failed**.
- **No usar `--strict`**: el Gherkin está en español (`DADO`/`CUANDO`/`ENTONCES`) y el validador estricto exige inglés; el comando correcto está en `README.md` y `AGENTS.md`.
- Trazabilidad: `docs/producto/trazabilidad.md` mapea 116 historias a specs, reglas y endpoints; la cifra de escenarios debe corregirse a 467.

## 5. Wireframes y diseño

- `README.md` enlaza Figma y describe 9 pantallas: Inicio, Sidebar, Buscar chats, Mi cuenta, Conversación, Carrito, Checkout, Historial y Detalle de pedido.
- `docs/design-system.md`: tokens, tipografía, espaciado, componentes y patrones; es del 2026-10-05 (Hito 2), no un wireframe del Hito 1.
- `docs/propuestas-ux.md`: 3 mecanismos de retroalimentación (reacción, CSAT de entrega, valoración de compra); implementados en frontend.
- **No hay export de wireframes en el repo.** El enlace a Figma se agregó el 2026-10-16 y requiere una cuenta del equipo.
- [`docs/wireframes/README.md`](wireframes/README.md) deja el **inventario de las 9 pantallas** y una **declaración de ausencia** con responsables (`@MathiasTL` y `@Ankarmin`). No se presenta el design system de octubre como wireframe de septiembre.

## 6. Qué falta para cerrar el Hito 1

- [ ] Completar `openspec/specs/retroalimentacion-cliente/spec.md` con los responsables reales (backend, frontend, QA).
- [ ] Actualizar `README.md` y `docs/producto/trazabilidad.md` a **124 requisitos / 467 escenarios**.
- [ ] Corregir `docs/uso-ia.md` para usar `validate --specs` sin `--strict`.
- [ ] Actualizar `docs/arquitectura/README.md` al conteo real de ADR y decidir el estado de ADR-0018.
- [x] Versionar o declarar la ausencia de wireframes (Figma + exports): [`docs/wireframes/README.md`](wireframes/README.md).
- [ ] Añadir la matriz funcionalidad → integrante a este documento o a `docs/producto/`.

## 7. Evidencia reproducible

```bash
npx @fission-ai/openspec@2.2.0 validate --specs
python scripts/check_links.py
git log --oneline -- docs/arquitectura/adr | head
```

Referencias: `README.md`, `docs/arquitectura/README.md`, `docs/arquitectura/c4.md`, `docs/arquitectura/modularizacion.md`, `docs/producto/trazabilidad.md`, `docs/design-system.md`, `docs/propuestas-ux.md`, `openspec/specs/`.
