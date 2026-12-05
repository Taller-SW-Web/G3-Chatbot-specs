# Guion de la demo final — Hito 6

> **Duración objetivo:** 8–10 minutos.
> **Objetivo:** demostrar el recorrido funcional, la integración con otros módulos, la seguridad, la arquitectura y la observabilidad, con un plan B si un servicio externo falla.
> **Regla:** no se presentan datos fake como reales. Si se usa un fallback, se dice en voz alta y se muestra la evidencia real disponible.
> **Estado 2026-12-05:** G6 responde (catálogo y promociones 200), #283 cerrado (directo 403), backend `e73ba39` y frontend `d979c6f`. Falta una cuenta de prueba verificada para grabar el recorrido completo; el APIM de G7 espera la clave de suscripción (#313). `/metrics` es interno (403 directo, sin ruta Kong).

## 1. Reparto sugerido

| Rol | Responsable | Qué presenta |
|---|---|---|
| Conducción | David / Mathias | Apertura, cierre y arquitectura |
| Demo funcional | Diego / Nikol | Home, chat, carrito, checkout, postventa |
| Seguridad y CI/CD | Sebastian | Gateway, auth, pipeline, OWASP |
| Observabilidad | Mathias | Health, logs, alertas y limitaciones |
| Q&A | Todo el equipo | Preguntas técnicas |

## 2. Preflight (24 h y 30 min antes)

- [ ] `GET /health` y `/health/ready` → 200.
- [ ] Frontend 200 y Kong `Via: kong`.
- [ ] `GET /api/v1/catalogo/productos` → 200 con productos. Si no, ejecutar el plan B de G6.
- [ ] Usuario demo verificado y sin MFA (o MFA disponible).
- [ ] G5 Ventas/Postventa arriba; G7 arriba; G2 con cotización.
- [ ] Carrito y conversaciones limpias.
- [ ] Datos demo: producto con SKU, dirección, documento, tarjeta de prueba.
- [ ] Ensayo completo con cronómetro y capturas de respaldo.

## 3. Guion minuto a minuto

| Min | Paso | Acción | Mensaje clave | Evidencia |
|---:|---|---|---|---|
| 0:00 | Apertura | Contexto: Canal Chatbot, cliente, 24 capacidades, 8 módulos | “Construimos un canal de compra conversacional, no un widget” | `README`, `resumen-funcional-final` |
| 0:45 | Arquitectura | Mostrar C4 final: Vercel → Kong → API → Postgres; outbox → RabbitMQ → consumidor | “Monolito modular, gateway y async entre procesos” | `arquitectura/final.md` |
| 1:30 | Home/catálogo | Abrir home, mostrar banner y productos | “Catálogo real desde G6” | Captura 1 |
| 2:00 | Chat | “Busco zapatillas para correr de menos de 300 soles” | “El LLM elige herramientas; los precios vienen de G6” | Captura 2 / E2E |
| 3:00 | Carrito | Agregar talla, cantidad y cupón | “Stock y total los valida el servidor” | Captura 3 |
| 4:00 | Checkout | Dirección, documento, envío, pago simulado | “Idempotencia y montos del servidor” | Captura 4 |
| 5:00 | Pedido | Confirmación y detalle; correo `fake` declarado | “Pedido PAGADO; el correo real es una limitación conocida” | Captura 5 |
| 6:00 | Postventa | Reclamo/devolución sobre pedido ENTREGADO | “G5 es la autoridad; el BFF valida titular y elegibilidad” | Captura 6 / acta G5 |
| 7:00 | Seguridad | Mostrar 401 sin token, gateway 403 directo, guards, ZAP/CodeQL | “Auth en pantallas y APIs; OWASP con evidencia y riesgos” | `seguridad/informe-pruebas-seguridad` |
| 8:00 | CI/CD | Mostrar run con contract, DAST, Trivy, Sonar, E2E | “Nada entra sin gates” | Run `46191208312` / `46139308487` |
| 9:00 | Observabilidad | Mostrar `/health`, `/health/dependencies`, la alerta #306 y las métricas internas | “Hay health/dependencies, alerta por issue y métricas internas; faltan dashboard y trazas” | `operacion/observabilidad-alertas` |
| 9:30 | Cierre | Estado real, límites y próximos pasos | “Demo funcional, integraciones reales y deuda declarada” | `evidencia-hito-6` |

## 4. Datos de demo

- **Usuario:** cuenta de prueba verificada; no usar datos personales reales.
- **Producto:** SKU con stock y talla; si G6 falla, producto semilla del fallback.
- **Dirección:** Av. Larco 123, Miraflores, Lima.
- **Pago:** tarjeta de prueba `4111 1111 1111 1111`, `12/30`, CVV `123`; sin cargo real.
- **Postventa:** pedido `ENTREGADO` de prueba; motivo y evidencia preparados.

No incluir tokens, contraseñas ni correos reales en capturas o diapositivas.

## 5. Plan B por dependencia

| Falla | Plan B | Qué se dice |
|---|---|---|
| G6 Productos | Mantener `PRODUCTS_MODE=fake` solo en entorno controlado o el video de la corrida certificada | “G6 responde; si vuelve a caer, mostramos el fallback y la evidencia real” |
| G5 Ventas/Postventa | Acta G5 + grabación de `PED-2026-00095`/`REC-2026-0015` | “La integración está certificada; hoy G5 no responde en vivo” |
| G7 Seguridad | Usuario ya autenticado o `SECURITY_MODE=fake` local | “Auth real certificada; usamos sesión preparada por disponibilidad” |
| LLM | Modo degradado y acciones rápidas | “El flujo de compra sigue; el LLM tiene fallback” |
| Kong | Mostrar backend directo solo como contingencia y declarar el riesgo | “Kong es el camino normal; el acceso directo responde 403 (#283 cerrado)” |
| SMTP | Mostrar `emailMode=fake` y la respuesta del flujo | “No enviamos correo real; es una limitación declarada” |
| Adjuntos | Usar adjunto ya cargado o evidencia grabada | “El almacenamiento local es efímero; Supabase es el cierre pendiente” |

## 6. Preguntas esperadas

- **¿Qué pasa si G6 falla?** Fallback documentado + issue de restauración; no se oculta.
- **¿Por qué `emailMode=fake`?** Decisión de no fingir SMTP; se declara y se propone SMTP real.
- **¿Cómo se protege el gateway?** Kong + `X-Gateway-Secret`; el backend directo responde 403 (#283 cerrado).
- **¿Qué cubre OWASP?** ZAP/CodeQL/Trivy/SCA + auth; limitaciones de ZAP pasivo y P1 abiertas.
- **¿Qué falta para producción?** SMTP real, observabilidad completa (dashboard/trazas/RUM), APIM de G7 con clave y el ensayo/grabación de la demo.

## 7. Criterio de cierre

La demo se considera lista cuando:

- [ ] El recorrido completo se ejecutó al menos una vez con datos semilla.
- [ ] Hay capturas/video y un run E2E asociado.
- [ ] El plan B está probado o grabado.
- [ ] Las limitaciones y P1 abiertas se dicen sin ambigüedad.
