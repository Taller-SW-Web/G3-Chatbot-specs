# Resumen funcional final — Canal Chatbot G3

> **Corte:** 2026-11-29.
> **Uso:** resumen de una página para la presentación final. No reemplaza las specs; enlaza la evidencia.

## 1. Qué es

Canal Chatbot es una aplicación web mobile-first de compra asistida por IA para el Marketplace deportivo. El cliente conversa, descubre productos, arma su carrito, paga y gestiona pedidos, reclamos y devoluciones sin salir del canal.

- **Actor:** cliente final.
- **Canal:** web mobile-first, aplicación propia de pantalla completa.
- **Arquitectura:** monolito modular por capacidad + hexagonal; 8 módulos backend/frontend y `shared/`.
- **Fuente de verdad:** `openspec/specs/` con 24 capacidades, 124 requisitos y 467 escenarios.

## 2. Capacidades

| Grupo | Capacidades | Estado |
|---|---|---|
| Identidad | Registro, verificación de correo, login, MFA, sesión, celular | Operativo; G7 real |
| Descubrimiento | Home, búsqueda, filtros, detalle, recomendación, ofertas | Operativo; G6 real (catálogo 200) |
| Compra | Carrito, stock, cupones, envío, checkout, pago simulado | Implementado; G6/G5 reales; el checkout exige cuenta |
| Pedido | Grabación, estados, seguimiento, confirmación | Implementado; G5 real |
| Postventa | Reclamos, devoluciones, CSAT, evidencias | Implementado; #284 cerrada |
| Conversación | Chat SSE, tool calling, acciones, modo degradado, adjuntos | Implementado |
| Retroalimentación | Reacciones, sugerencias, CSAT, valoración | Implementado |

## 3. Estado operativo al corte

- **Frontend:** 200 en Vercel.
- **Backend:** `/health` 200; `/health/ready` por Kong 200; OpenAPI 49 rutas.
- **Gateway:** Kong 3.9.5; rate limit perimetral; backend directo 403 (`GATEWAY_REQUIRED`).
- **Catálogo:** 200 con productos y promociones reales; el host APIM configurado sigue en NXDOMAIN y se usa una URL operativa.
- **Integraciones:** G7 real; G5 certificado; G2 por contrato; G6 operativo.
- **Correo:** `EMAIL_MODE=fake` (no envía correo real).
- **Adjuntos:** `ATTACHMENT_STORAGE=supabase`.
- **Seguridad:** guards/JWT/401; #283/#284/#288 cerradas; CSP en `Report-Only`; ZAP/IDOR autenticado declarado como limitación.
- **Observabilidad:** health/ready, dependencias, correlación, alerta por issue y `/metrics` interno; sin dashboard/trazas/RUM.

## 4. URLs y datos de demo

| Elemento | Valor |
|---|---|
| Frontend | `https://g3-chatbot-frontend.vercel.app` |
| Backend | `https://g3-chatbot-backend.up.railway.app` |
| Gateway | `https://g3-chatbot-gateway-production.up.railway.app` |
| Health | `/health`, `/health/ready` |
| OpenAPI | `/openapi.json`, `/docs` |
| Usuario demo | Cuenta de prueba con correo verificado (pendiente de credencial en producción) |
| Pago | Tarjeta simulada `4111 1111 1111 1111`, `12/30`, CVV `123` |

## 5. Límites que se deben declarar

1. **G6/APIM**: el catálogo responde 200, pero el host APIM configurado sigue en NXDOMAIN; el backend usa una URL operativa y hay que confirmar la definitiva con G6.
2. **SMTP fake**: el correo de confirmación no se envía realmente.
3. **Observabilidad parcial**: `/metrics` es interno (403 directo), hay alertas por issue y dependencias, pero faltan dashboard, trazas y RUM.
4. **APIM de G7 (#313)**: el código está mergeado, pero falta la clave `SECURITY_SUBSCRIPTION_KEY` y la configuración en Railway; producción sigue usando G7 directo.
5. **Demo**: falta una cuenta de prueba verificada y el ensayo/grabación del recorrido completo.
6. **ZAP/IDOR autenticado**: el ZAP es pasivo y la prueba con dos clientes reales queda declarada como limitación en el informe de seguridad.
7. **`checkSuites`**: el owner debe decidir si desactiva Wait for CI o mueve el deploy a GitHub Actions; el monitoreo ya no falla sobre el commit.
8. **Roster**: el repositorio documenta 7 cuentas; el brief habla de 6. Aclarar antes de la presentación.

## 6. Evidencia

- Arquitectura: [`docs/arquitectura/final.md`](../arquitectura/final.md) y [`c4.md`](../arquitectura/c4.md).
- Hitos 1–5: [`evidencia-hito-1.md`](../evidencia-hito-1.md), [`evidencia-hito-2.md`](../evidencia-hito-2.md), [`evidencia-hito-3.md`](../evidencia-hito-3.md), [`evidencia-hito-4.md`](../evidencia-hito-4.md), [`evidencia-hito-5.md`](../evidencia-hito-5.md).
- Hito 6: [`evidencia-hito-6.md`](../evidencia-hito-6.md), [`seguridad/informe-pruebas-seguridad.md`](../seguridad/informe-pruebas-seguridad.md), [`operacion/observabilidad-alertas.md`](../operacion/observabilidad-alertas.md), [`demo/guion-demo-final.md`](../demo/guion-demo-final.md).
- Plan: [`odd/tasks/hito-6.md`](../../odd/tasks/hito-6.md).

## 7. Mensaje de cierre

“Construimos un canal de compra conversacional completo, con arquitectura modular, integraciones reales G5/G6/G7, CI/CD con seguridad y evidencia de performance. G6 ya responde; lo que queda es cierre operativo: observabilidad completa, SMTP real, APIM de G7 y el ensayo/grabación de la demo. No ocultamos los límites: los declaramos y mostramos el plan.”
