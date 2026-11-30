# Informe de pruebas de seguridad y desarrollo seguro OWASP — Hito 6

> **Fecha de corte:** 2026-11-29.
> **Commits:** backend `ef195cb`, frontend `0c24277`.
> **Alcance:** pipeline de seguridad, resultados de las herramientas, mapeo operativo a OWASP Top 10:2025, hallazgos y riesgos residuales.
> **Regla:** este informe no declara “seguridad cerrada”. Distingue lo que se ejecutó, lo que se observó y lo que sigue abierto.

## 1. Resumen

| Evidencia | Herramienta | Run / artefacto | Resultado |
|---|---|---|---|
| DAST | OWASP ZAP baseline + API passive scan | Backend CI [46191208312](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46191208312), job `DAST (OWASP ZAP)`; artefacto `dast-zap-report` | 0 High, 0 Medium, 3 Low, 5 Info |
| SAST | CodeQL backend/frontend | [46191208226](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46191208226), [46139308477](https://github.com/Taller-SW-Web/G3-Chatbot-frontend/actions/runs/46139308477) | 0 alertas abiertas |
| SCA | Trivy, `pip-audit --strict`, `pnpm audit`, Dependency Review | Jobs del backend/frontend CI | Sin vulnerabilidades altas/críticas abiertas; sin excepciones vigentes |
| Secret scanning | GitHub secret scanning + push protection | Ambos repos | 0 alertas abiertas |
| Pruebas de auth | JWT/JWKS, `require_customer`, guards, 401 | `tests/unit`, `tests/integration`, E2E | Implementadas; falta prueba adversarial de dos clientes/IDOR |

**Conclusión:** hay al menos **dos evidencias** (ZAP y CodeQL/SCA). Los P1 #283, #284 y #288 están cerrados y desplegados; quedan como límites el ZAP pasivo, la CSP en `Report-Only` y la prueba IDOR autenticada.

## 2. Mapeo OWASP Top 10:2025

| Categoría | Control / evidencia | Estado | Riesgo residual |
|---|---|---|---|
| **A01 Broken Access Control** | `require_customer`, ownership por recurso, guards de 8 pantallas, tests de 401/404; `chat_sid` anónimo separado | 🟢 Mitigado | #283/#284/#286 cerrados (403 directo, doble barrera e idempotencia por cliente); falta ZAP autenticado |
| **A02 Security Misconfiguration** | Cookies `httpOnly/Secure/SameSite`, HSTS, X-Frame-Options, CSP, Kong, `problem+json` | 🟡 Parcial | #283 cerrado (`GATEWAY_SHARED_SECRET` activo, 403 directo); CSP en `Report-Only`; `EMAIL_MODE=fake` |
| **A03 Software Supply Chain Failures** | Dependabot, `pip-audit`/`pnpm audit` bloqueantes, Trivy, Dependency Review, GitHub Actions fijadas por SHA | 🟢 Cubierto | Sin alertas abiertas al corte |
| **A04 Cryptographic Failures** | TLS/HSTS, JWT RS256 con JWKS, refresh en cookie httpOnly, HMAC para OTP/URLs de adjuntos | 🟢 Cubierto | Revisar rotación de secretos y longitud de claves |
| **A05 Injection** | SQLAlchemy parametrizado, sanitización de Markdown/HTML, prompt injection delimitado, CodeQL | 🟡 Parcial | Faltan pruebas de inyección en uploads/SSRF; CodeQL no cubre lógica de negocio |
| **A06 Insecure Design** | 24 specs, ADRs, rate limits, idempotencia, doble barrera en reclamos | 🟢 Mitigado | #284/#286 cerrados; doble barrera y scoping por cliente desplegados |
| **A07 Authentication Failures** | Login/MFA, refresh single-flight, rate limit, 401 `problem+json` | 🟢 Mitigado | #287 cerrado (401 con `Set-Cookie` de borrado); falta prueba de reutilización a nivel API |
| **A08 Software and Data Integrity Failures** | CI bloqueante, contract tests con hash, migraciones versionadas, Trivy | 🟢 Cubierto | Sin firma de artefactos/SBOM formal (aceptado para el alcance) |
| **A09 Security Logging and Alerting Failures** | Logs estructurados, `X-Correlation-Id`, `/metrics`, `/health/dependencies`, alerta por issue | 🟡 Parcial | #288 cerrado (correo enmascarado); faltan dashboard, trazas y retención; ver `docs/operacion/observabilidad-alertas.md` |
| **A10 Mishandling of Exceptional Conditions** | 500 sanitizado con `ERROR_INTERNO` (#291), `problem+json`, timeouts, fail-closed | 🟡 Parcial | El 404 de G6 se propaga como `RECURSO_NO_ENCONTRADO`; faltan pruebas de errores en cascada |

## 3. Evidencia por herramienta

### 3.1 ZAP

- Job `DAST (OWASP ZAP)` en backend CI; baseline + API scan pasivo.
- Artefacto `dast-zap-report` con `summary.md`: 0 High, 0 Medium, 3 Low, 5 Info.
- **Limitación:** no autentica, no prueba IDOR ni lógica de negocio; los 3 Low requieren revisión manual.
- `G3-Chatbot-backend/docs/seguridad/zap-exceptions.md` no tiene excepciones vigentes.

### 3.2 CodeQL

- Backend y frontend en verde; 0 alertas abiertas al corte.
- **Limitación:** no detecta IDOR, lógica de negocio ni configuración de producción.

### 3.3 Dependencias

- `pip-audit --strict -r requirements.txt` y `pnpm audit --audit-level=high` son bloqueantes.
- Trivy escanea filesystem e imagen; Dependency Review en PR.
- Sin excepciones vigentes; Dependabot sin alertas abiertas.

### 3.4 Autenticación y autorización

- Backend: `require_customer` en endpoints protegidos; JWT/JWKS con issuer configurable; 401 `REQUIERE_SESION`.
- Frontend: `AuthGuard` en 8 pantallas; refresh single-flight; cookies `chat_rt`/`chat_chg`.
- Pruebas: `tests/unit/shared/test_h4_s6_security_guards_and_limits.py`, tests de auth en frontend, E2E.
- **Verificado:** gateway directo 403 `GATEWAY_REQUIRED` (#283) y pertenencia por cliente en devoluciones/reclamos (#284/#286). **Limitación:** la prueba IDOR con dos clientes reales y ZAP autenticado requiere credenciales de producción y queda declarada en §4.

## 4. Hallazgos y estado

| ID | Hallazgo | Severidad | Estado | Evidencia |
|---|---|---|---|---|
| #283 | Backend público acepta tráfico directo sin `X-Gateway-Secret` | P1 | ✅ Cerrado | Directo `/api/v1/sesion/perfil` → 403 `GATEWAY_REQUIRED`; Kong → 401; deploy `7fee422` |
| #284 | `POST /devoluciones` sin titular/estado/plazo/evidencia antes de G5 | P1 | ✅ Cerrado | `return_eligibility.py` + tests; merge `068148e` |
| #288 | `FakeEmailSender` registra correo completo | P1 | ✅ Cerrado | `mask_email` + test `caplog`; merge `3906497` |
| #287 | Refresh inválido no limpia cookies | P2 | ✅ Cerrado | 401 con `Set-Cookie` Max-Age=0; merge `30e8e55` |
| #286 | Replays de idempotencia sin `customer_id` | P2 | ✅ Cerrado | Scope por cliente; merge `e40ffad` |
| #289 | Uploads leen todo antes del límite de 5 MB | P2 | ✅ Cerrado | `read_upload_limited`; merge `4eff127` |
| — | CSP en `Report-Only` | P2 | 🟡 Abierto | Headers del frontend; activar con reportes y excepciones |
| — | ZAP pasivo / IDOR autenticado | P2 | 🟡 Limitación aceptada | Job DAST; requiere credenciales reales y sesión de producción |

## 5. Conclusión

- **Evidencias válidas:** ZAP + CodeQL + SCA; se pueden presentar como “2+ pruebas” explicando su alcance.
- **No se puede declarar OWASP cerrado al 100 %:** los P1 están cerrados; quedan CSP `Report-Only`, ZAP pasivo/IDOR autenticado y A09 (dashboard/trazas/retención).
- **Acción previa a la demo:** verificado 403 directo, doble barrera e idempotencia por cliente; declarar ZAP/IDOR como límite.
- **Acción posterior:** dashboard/trazas/retención (A09), ZAP autenticado/IDOR con dos clientes reales y revisión manual de los 3 Low.
