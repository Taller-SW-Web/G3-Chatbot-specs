# Evidencia de integración G3 ↔ G5 (Ventas y Postventa)

> **Fecha de la corrida:** 2026-11-28 (26/11/2026 21:10–21:29 Lima; 27/11 02:10–02:29 UTC).
> **Versión:** resumen saneado del acta externa; no incluye tokens, cuentas ni datos personales.
> **Resultado:** **conforme**. Sin duplicados, sin cargos reales y con montos consistentes.
> **Estado:** evidencia versionada para el Hito 3/6; el original vive fuera del repositorio y no se enlaza.

## 1. Alcance

- Canal `CHATBOT` contra G5 M1 Ventas y M2 Postventa.
- Backend G3 `https://g3-chatbot-backend.up.railway.app`.
- Auth G7; token de cliente y token de servicio `modulo-chatbot`.
- Datos de prueba: cliente de pruebas, producto `ADI-IE7261-NEG-40` (1 unidad), dirección en Miraflores, pago simulado.

## 2. Casos ejecutados

| Caso | Procedimiento | Resultado |
|---|---|---|
| **CP-01 Checkout idempotente** | `POST /api/v1/checkout` con `Idempotency-Key`; corte del cliente a los ~2 s; reintento con la misma clave y payload | Intento 1: timeout sin respuesta. Intento 2: **201**, `checkoutId` `0e77c14a-4bad-4a32-9bcc-d76952f050d4`, **`PED-2026-00095`**, total **189.90**, `PENDING_PAYMENT`. G5 confirmó **un solo pedido** y luego `PAGADO` |
| **CP-02 Pago simulado** | `POST /api/v1/checkout/{id}/pago` con tarjeta de prueba | **200 APROBADO**, VISA `****1111`, `SIM-3c3a556e-d649-4150-b710-49063fab77f1`, 189.90. G5 confirmó `PAGADO` por el outbox (`/pagos/notificacion`, scope `ventas:pagos:webhook`) |
| **CP-03 Reclamo** | `POST /api/v1/reclamos` sobre `PED-2026-90203` (`ENTREGADO`), motivo `PRODUCTO_DEFECTUOSO_O_INCORRECTO` | **201**, **`REC-2026-0015`**, `REGISTRADO`, SLA **2026-12-18**, `EN_PLAZO`; G5 confirmó canal `CHATBOT` |
| **CP-04 Devolución** | `POST /api/v1/devoluciones` sobre el mismo pedido, con evidencia | **201**, **`DEV-2026-0030`**, estado registrado; G5 confirmó |
| **Consultas** | `GET /api/v1/reclamos/me` y `GET /api/v1/devoluciones/me` con el token del cliente | **200** con los registros creados |

## 3. Evidencia y límites

- El acta original está en la raíz del workspace (`informe-pruebas-integracion-g3-g5-2026-11-28.md`) y sus anexos en `%TEMP%`; **no estaban versionados**. Este documento es la versión saneada y enlazable.
- No se incluyen tokens, correos, cuentas ni tarjetas; los IDs de pedido/reclamo/devolución son de prueba.
- La corrida se hizo con G5 real; no se ejecutó un cargo real.
- **Limitación:** la disponibilidad de G5 en la demo no está garantizada (cold start documentado). Tener el acta y una grabación como respaldo.

## 4. Conclusión

La integración G3 ↔ G5 está **certificada**: checkout idempotente, pago, reclamo, devolución y consultas. Es evidencia válida para el Hito 3 (integración vía API) y el Hito 6 (funcionalidades integradas), con la salvedad de que la integración real es posterior al Hito 3 y de que G5 puede no estar disponible en vivo.
