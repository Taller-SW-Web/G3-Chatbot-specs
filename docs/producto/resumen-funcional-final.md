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
| Descubrimiento | Home, búsqueda, filtros, detalle, recomendación, ofertas | Operativo; G6 caído al corte |
| Compra | Carrito, stock, cupones, envío, checkout, pago simulado | Implementado; catálogo y G5 condicionan la demo |
| Pedido | Grabación, estados, seguimiento, confirmación | Implementado; G5 real |
| Postventa | Reclamos, devoluciones, CSAT, evidencias | Implementado; #284 abierta |
| Conversación | Chat SSE, tool calling, acciones, modo degradado, adjuntos | Implementado |
| Retroalimentación | Reacciones, sugerencias, CSAT, valoración | Implementado |

## 3. Estado operativo al corte

- **Frontend:** 200 en Vercel.
- **Backend:** `/health` 200, `/health/ready` 200; OpenAPI 47 rutas.
- **Gateway:** Kong 3.9.5; rate limit perimetral.
- **Catálogo:** 404/503 por G6 caído (“Azure Container App - Unavailable”).
- **Integraciones:** G7 real; G5 certificado; G2 por contrato; G6 caído.
- **Correo:** `EMAIL_MODE=fake` (no envía correo real).
- **Adjuntos:** `ATTACHMENT_STORAGE=local` sobre volumen efímero.
- **Seguridad:** guards/JWT/401; #283/#284/#288 abiertas; CSP en `Report-Only`.
- **Observabilidad:** health/ready, correlation y logs; sin métricas/dashboard/alertas.

## 4. URLs y datos de demo

| Elemento | Valor |
|---|---|
| Frontend | `https://g3-chatbot-frontend.vercel.app` |
| Backend | `https://g3-chatbot-backend.up.railway.app` |
| Gateway | `https://g3-chatbot-gateway-production.up.railway.app` |
| Health | `/health`, `/health/ready` |
| OpenAPI | `/openapi.json`, `/docs` |
| Usuario demo | Cuenta de prueba con correo verificado (no datos reales) |
| Pago | Tarjeta simulada `4111 1111 1111 1111`, `12/30`, CVV `123` |

## 5. Límites que se deben declarar

1. **G6 Productos caído**: sin catálogo no hay búsqueda/carrito real; la demo usa fallback declarado o evidencia grabada.
2. **SMTP fake**: el correo de confirmación no se envía realmente.
3. **Adjuntos locales**: se pierden al recrear el servicio; Supabase Storage está pendiente de configuración.
4. **Gateway bypass #283**: el backend público no exige el secreto de Kong.
5. **Devoluciones #284**: falta la doble barrera antes de G5.
6. **PII en logs #288**: `FakeEmailSender` registra el correo completo.
7. **Observabilidad**: no hay alertas/dashboard; el warm-up es el único detector del catálogo.
8. **Roster**: el repositorio documenta 7 cuentas; el brief habla de 6. Aclarar antes de la presentación.

## 6. Evidencia

- Arquitectura: [`docs/arquitectura/final.md`](../arquitectura/final.md) y [`c4.md`](../arquitectura/c4.md).
- Hitos 1–5: [`evidencia-hito-1.md`](../evidencia-hito-1.md), [`evidencia-hito-2.md`](../evidencia-hito-2.md), [`evidencia-hito-3.md`](../evidencia-hito-3.md), [`evidencia-hito-4.md`](../evidencia-hito-4.md), [`evidencia-hito-5.md`](../evidencia-hito-5.md).
- Hito 6: [`evidencia-hito-6.md`](../evidencia-hito-6.md), [`seguridad/informe-pruebas-seguridad.md`](../seguridad/informe-pruebas-seguridad.md), [`operacion/observabilidad-alertas.md`](../operacion/observabilidad-alertas.md), [`demo/guion-demo-final.md`](../demo/guion-demo-final.md).
- Plan: [`odd/tasks/hito-6.md`](../../odd/tasks/hito-6.md).

## 7. Mensaje de cierre

“Construimos un canal de compra conversacional completo, con arquitectura modular, integraciones reales G5/G7, CI/CD con seguridad y evidencia de performance. Lo que queda es cierre operativo: G6, observabilidad, SMTP/Storage y los P1 de seguridad. No ocultamos los límites: los declaramos y mostramos el plan.”
