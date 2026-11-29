# Evidencia del Hito 3 — Demo 1

> **Fecha de corte:** 2026-11-29 (UTC).
> **Estado:** **Parcial**. La funcionalidad existe y está desplegada, pero no hay evidencia histórica del demo y el catálogo de producción está degradado por G6.
> **Commits:** backend `ef195cb`, frontend `0c24277`, specs `7f45b33`.

## 1. Matriz de la rúbrica

| Criterio | Peso | Estado | Evidencia | Brecha |
|---|---:|---|---|---|
| Descripción del módulo y funcionalidades | 10 % | **Cumple** | `README.md` §2, `docs/producto/alcance.md`, `epicas.md`, 24 specs | Falta un resumen de presentación único |
| Diagramas de contexto y arquitectura | 20 % | **Cumple con reserva** | `docs/arquitectura/c4.md` niveles 1–3; ADR-0020/0023/0031 | La vista de despliegue no incluye Kong y conserva “preview por PR” |
| Primer Demo funcional | 25 % | **Parcial** | `docs/casos-prueba-hito-3.md`; E2E CI; frontend 200 | Sin guion/capturas/video del demo; G6 caído; E2E real 1/3 |
| Uso de IA y código generado | 15 % | **Parcial** | `docs/uso-ia.md`; evals 9/9 [46166152507](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46166152507) | `uso-ia.md` tenía afirmaciones obsoletas (OutputValidator, evals, rate limit) |
| Integración con otro módulo vía API | 10 % | **Parcial** | G5 certificado; G7 real; contratos G7/G6/G2/G5; `tests/contract/` | En el Hito 3 la integración fue mock; el acta G5 no estaba versionada |
| Proyecto desplegado y funcionando | 20 % | **Parcial** | `/health` 200, `/health/ready` 200, frontend 200, Kong 3.9.5 | Catálogo 404/503 por G6; correo `fake`; adjuntos `local` |

**Resultado:** 2 de 6 criterios cumplen; 4 son parciales. No se puede presentar como 100 %.

## 2. Demo funcional

- Guion: [`demo/guion-hito-3.md`](demo/guion-hito-3.md).
- Casos: [`casos-prueba-hito-3.md`](casos-prueba-hito-3.md) (histórico, escrito contra `main`/octubre).
- E2E de CI: run [46139308487](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/actions/runs/46139308487), 26 E2E en verde con módulos fake.
- E2E real: run [46170508677](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/actions/runs/46170508677), **1/3**: E2E-06 y E2E-07 fallan porque el carrusel de productos no aparece.
- No existe grabación, captura ni run de la demo del 2026-10-17/24. El plan `odd/tasks/hito-3.md` deja H3-19/H3-20 abiertos y registra que el registro/sesión estaba roto al 2026-10-24.

## 3. Uso de IA

- Documento: [`uso-ia.md`](uso-ia.md). Corregido en este cambio: `OutputValidator` está implementado y cableado; `tests/evals/` existe; el rate limit está implementado en auth/carrito/Kong; la validación es `openspec validate --specs`, no `--strict`.
- Evals reales: **9/9, 0 skipped**, run [46166152507](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46166152507), modelo `gpt-6-luna`.
- Gap real: no existe `evals/intenciones.jsonl` con 120 frases/90 % de ADR-0005; los 9 casos no equivalen a esa cobertura. Declararlo si preguntan.

## 4. Integración vía API

- **G5 Ventas/Postventa:** certificado el 2026-11-28; `PED-2026-00095` (189.90, `PAGADO`), `REC-2026-0015`, `DEV-2026-0030`; consultas `/me` 200. Resumen saneado en [`evidencia-integracion-g5.md`](evidencia-integracion-g5.md).
- **G7 Seguridad:** real desde el 2026-11-06 (registro, verificación, login/MFA, issuer y scopes). Ver [`evidencia-integracion-g7.md`](evidencia-integracion-g7.md).
- **G6 Productos:** contrato y tests, pero el host está caído al corte (“Azure Container App - Unavailable”); el BFF responde 404/503. **No es una integración operativa hoy.**
- **G2 Despacho:** contrato y `DISPATCH_MODE`; no hay verificación en vivo al corte.

**Nota histórica:** en el Hito 3 la integración real estaba fuera de alcance y se usaron mocks (ADR-0017/0022). La evidencia G5/G7 es posterior; se documenta para no confundir “Hito 3” con “estado actual”.

## 5. Despliegue

| Verificación | Resultado |
|---|---|
| Frontend `https://g3-chatbot-frontend.vercel.app` | 200 |
| Backend `/health` | 200 `{"status":"ok","emailMode":"fake"}` |
| Backend `/health/ready` | 200 `{"status":"ok","database":"up"}` |
| Kong `/health` | 200; `Via: 1.1 kong/3.9.5` |
| `/api/v1/catalogo/productos` | 404/503 (G6) |
| `/api/v1/chat/conversaciones` directo | 200/201 sin `X-Gateway-Secret` (#283) |

## 6. Pendientes para cerrar el Hito 3

- [ ] Restaurar G6 o aprobar el fallback de catálogo para la demo.
- [ ] Re-ejecutar el E2E real y dejar el run en verde; si falla, documentar el fallo.
- [ ] Grabar o capturar el recorrido de demo con fecha y datos; enlazarlo aquí.
- [ ] Versionar el acta G5/G7 (ya hay resumen saneado) y enlazar los anexos.
- [ ] Actualizar `casos-prueba-hito-3.md` para que no hable de `main`/staging.
- [ ] Declarar `emailMode=fake` y `ATTACHMENT_STORAGE=local` como límites de la demo.

## 7. Referencias

`README.md`, `docs/producto/`, `docs/arquitectura/c4.md`, `docs/uso-ia.md`, `docs/casos-prueba-hito-3.md`, `docs/evidencia-integracion-g5.md`, `docs/evidencia-integracion-g7.md`, `docs/operacion/estado-produccion.md`.
