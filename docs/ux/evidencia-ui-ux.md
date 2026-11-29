# Evidencia de UI/UX mejorada — Hito 6

> **Corte:** 2026-11-29.
> **Estado:** **Parcial**. Hay evidencia sólida de performance y mobile-first; faltan capturas antes/después y auditoría WCAG manual.
> **Fuente:** frontend `docs/evaluacion-integral-frontend.md`, `docs/rendimiento-lighthouse.md`, `docs/visual-*.png`, design system y E2E.

## 1. Lo que existe

| Evidencia | Resultado |
|---|---|
| Lighthouse móvil en CI | Job `Lighthouse CI` en frontend [46139308487](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/actions/runs/46139308487); presupuestos LCP/TBT/CLS/peso/accesibilidad |
| Mejoras antes/después | LCP de `/carrito` 4206 → 1758 ms; JS de home 400,2 → 295,1 KB; TBT 783 → 109 ms |
| E2E mobile-first | 390/820/1280 px; 26 E2E en CI |
| Design system | `docs/design-system.md`: tokens, tipografía, espaciado, componentes, patrones |
| Propuestas UX | `docs/propuestas-ux.md`: reacción, CSAT de entrega y valoración de compra; implementadas |
| Capturas | 5 `docs/visual-*.png` (estado previo a los fixes del 28/11) |

## 2. Lo que falta

- Capturas **antes/después** de las mismas pantallas (Home, Chat, Carrito, Checkout, Pedidos).
- Auditoría **axe** y revisión manual **WCAG 2.2 AA** (teclado, foco, contraste, lector de pantalla).
- Cerrar #209 (RatingPopup sin flechas/roving tabindex) y #211 (ChatWindow sin `aria-live`); #210/PR #213 (PII en localStorage) también afecta la defensa de privacidad.
- Lighthouse no audita `/checkout`, `/pedidos` ni modales porque requieren sesión.
- Evidencia de la UI final con los fixes del 2026-11-28.

## 3. Estado de issues/PRs

| Item | Estado |
|---|---|
| #209 RatingPopup teclado | PR #212 abierto, checks verdes, review required |
| #210 PII en localStorage | PR #213 abierto, checks verdes, review required |
| #211 ChatWindow aria-live | Sin PR |
| H5-F1 evaluación integral | Cerrada: PR #198 mergeado, #145 cerrada, P1 #182–#191 cerrados |
| Frontend CI | 978 unitarias (5 skipped), 26 E2E, Lighthouse y Sonar en verde |

## 4. Checklist WCAG mínimo para la demo

- [ ] Navegación completa con teclado (Tab, Shift+Tab, Enter, Escape, flechas en radios).
- [ ] Foco visible y foco atrapado en modales/drawers; Escape cierra.
- [ ] `aria-live`/`role=log` en chat; mensajes nuevos anunciados una vez.
- [ ] Contraste ≥ 4.5:1 en texto normal y ≥ 3:1 en texto grande.
- [ ] Imágenes con alt; controles con nombre accesible.
- [ ] `prefers-reduced-motion` respetado.
- [ ] Viewports 390/820/1280 sin overflow ni tap targets < 44 px.
- [ ] axe sin issues critical/serious en las pantallas principales.

## 5. Evidencia a producir

- Capturas antes/después por pantalla, con fecha y commit.
- Reporte axe (JSON/HTML) y checklist WCAG firmado.
- Captura de la navegación por teclado y del chat con lector de pantalla.
- Enlace al run de Lighthouse y a los PRs mergeados.

## 6. Conclusión

La UI/UX mejoró de forma medible en performance y mobile-first, pero el criterio de 10 % no está cerrado: faltan evidencia visual comparativa y accesibilidad manual. Cerrar #209/#211 y producir las capturas/axe es el mínimo para presentarlo.
