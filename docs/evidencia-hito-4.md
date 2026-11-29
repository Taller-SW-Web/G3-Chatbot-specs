# Evidencia del Hito 4 — Integración

> **Fecha de corte:** 2026-11-29 (UTC).
> **Estado:** **Parcial**. CI/CD y diseño de APIs cumplen; la demo y la seguridad tienen brechas de evidencia y P1 abiertas.
> **Commits:** backend `ef195cb`, frontend `0c24277`, specs `7f45b33`.

## 1. Matriz de la rúbrica

| Criterio | Peso histórico | Estado | Evidencia | Brecha |
|---|---:|---|---|---|
| Implementación de CI/CD (build, compile, test, deploy) | 12/20 | **Cumple** | Backend CI [46191208312](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46191208312); frontend CI [46139308487](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/actions/runs/46139308487); Railway/Vercel desde `development`; `verify-production.yml` | No hay job `deploy` en GitHub Actions; H5-C3 abandonada |
| Diseño de APIs | 13/20 | **Cumple** | `docs/openapi.json` 47 paths; `/docs` 200; `export_openapi.py --check`; contract tests G7/G6/G2/G5 | Versión de API `0.1.0` sin política de versionado; A5/A17 contradictorios en contratos |
| Demo funcional: nuevas funcionalidades y mejoras | 0 % histórico | **No cumple (evidencia)** | SPEC-04/07/08/12–16 implementadas; E2E CI | No existe `docs/evidencia-hito-4.md` ni guion; no hay captura/grabación; la demo de noviembre usó Ventas/Despacho fake |
| Seguridad: autenticación en pantallas y APIs | 10/20 | **Parcial** | `AuthGuard` en 8 pantallas; `require_customer`; JWT/JWKS; 401 `problem+json`; cookies `chat_rt/chat_chg` | #283 bypass, #284 devoluciones, #288 PII, #287 cookies, #286 idempotencia; CSP `Report-Only` |

**Resultado:** 2 de 4 criterios cumplen; demo no cumple por evidencia; seguridad parcial.

## 2. CI/CD

| Evidencia | Resultado |
|---|---|
| Backend CI `ef195cb` [46191208312](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46191208312) | ✅ 20 jobs: Validate, Contract, Unit, Integration ×6, Coverage, Docker+Trivy, Dependency audit, DAST ZAP, Gateway, Dependency review, Sonar, `test` |
| Backend CodeQL [46191208226](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46191208226) | ✅ |
| Frontend CI `0c24277` [46139308487](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/actions/runs/46139308487) | ✅ 12 jobs: Validate, Unit, Build, Lighthouse, Security, E2E, Sonar, `check` |
| Frontend CodeQL [46139308477](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/actions/runs/46139308477) | ✅ |
| Deploy | Railway Vercel desde `development`; migraciones en pre-deploy; `Wait for CI` y Deployment Checks |

**Nota:** H5-C3 (deploy por GitHub Actions con aprobación) se abandonó por decisión del owner; no es un requisito del Hito 4, pero debe declararse como riesgo si el curso exige aprobación manual.

## 3. Diseño de APIs

- `docs/openapi.json`: 47 paths; `/openapi.json` y `/docs` públicos por Kong.
- `python scripts/export_openapi.py --check` pasa.
- `tests/contract/`: 44 casos G7/G6/G2/G5 con `contracts.lock.json` y job bloqueante.
- Contratos: `docs/contratos-integracion.md`; pendiente corregir A5/A17 y la versión de G6.
- Errores: `application/problem+json`; 400/401/403/404/409/429/503 documentados.
- Pendiente: política de versión de API (`info.version` 0.1.0) y documentar el 500 como problem+json.

## 4. Demo funcional

- Guion: [`demo/guion-hito-4.md`](demo/guion-hito-4.md).
- Flujo: búsqueda → carrito → envío → pago → pedido → correo.
- E2E CI: 26 tests; jobs `E2E` verdes con módulos fake.
- E2E real: [46170508677](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/actions/runs/46170508677) → 1/3 (E2E-06/E2E-07 fallan).
- **No hay `docs/evidencia-hito-4.md` histórico, ni guion original, ni capturas/video.** La demo del 2026-11-07 usó Ventas y Despacho fake; la integración real G5 llegó en noviembre.
- Estado actual: catálogo 404/503 por G6; correo `fake`; #283/#284 abiertas.

## 5. Seguridad de autenticación

- Frontend: `src/shared/auth/AuthGuard.tsx` protege checkout, cuenta, pedido, pedidos, devolución, reclamo, seguimiento y sugerencias; refresh single-flight; tests de sesión activa/sin token/vencida/refresh.
- Backend: `require_customer` en endpoints protegidos; JWT/JWKS con issuer configurable; `GET /api/v1/pedidos` y `POST /api/v1/checkout` responden 401 sin token.
- Cookies `chat_rt`/`chat_chg` httpOnly; refresh rotativo; rate limit en auth/chat; Kong rate limiting.
- **P1 abiertas:** #283 (bypass de gateway), #284 (devoluciones sin doble barrera), #288 (PII en logs). **P2:** #287 (cookies), #286 (idempotencia), #289 (uploads). CSP en `Report-Only`.

## 6. Pendientes para cerrar el Hito 4

- [ ] Restaurar G6 o documentar fallback; repetir el flujo con datos reales.
- [ ] Grabar/capturar la demo con fecha, IDs y URLs; enlazarla en este documento.
- [ ] Cerrar #283/#284/#288 o declarar mitigación; actualizar la evidencia de seguridad.
- [ ] Corregir `casos-prueba-hito-4.md` (Playwright sí corre en CI; ya no hay `test.fixme`).
- [ ] Actualizar `docs/contratos-integracion.md` (A5/A17, versión G6).
- [ ] Documentar la decisión sobre H5-C3 (deploy sin aprobación) si el curso la exige.

## 7. Referencias

`docs/ci-pipeline.md`, `docs/openapi.json`, `docs/contratos-integracion.md`, `docs/seguridad/informe-pruebas-seguridad.md`, `docs/evidencia-integracion-g5.md`, `docs/evidencia-integracion-g7.md`, `docs/operacion/estado-produccion.md`.
