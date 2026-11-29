# Evidencia de integración G3 ↔ G7 (Seguridad)

> **Corte:** 2026-11-29.
> **Estado:** integración real desde el 2026-11-06; autenticación, registro, verificación y MFA probados contra G7.
> **Alcance:** no incluye tokens, secretos ni datos personales.

## 1. Qué se integró

- **Registro:** `POST /auth/registro` contra G7; estado `PENDIENTE_VERIFICACION`.
- **Verificación de correo:** `POST /auth/verificar-correo` y reenvío.
- **Login:** `POST /auth/login`; soporte MFA (`mfaRequerido`, `challengeToken`, canal EMAIL/SMS).
- **Sesión:** access token JWT + refresh en cookie httpOnly; refresh single-flight en frontend.
- **Token de servicio:** cliente `modulo-chatbot`, issuer configurable y scopes de introspección.
- **Validación local:** JWKS/RS256 con issuer esperado; 401 `problem+json` en endpoints protegidos.

## 2. Evidencia

| Evidencia | Dónde |
|---|---|
| Cliente `modulo-chatbot` y scope `tokens:introspeccion` | `odd/tasks/hito-4.md` (H4-S3), `docs/contratos-integracion.md` §3.1 |
| Registro, verificación y MFA reales | `odd/tasks/hito-4.md` (H4-S4), 2026-11-06 |
| JWT/JWKS y `require_customer` | Backend `src/shared/infrastructure/auth/`, tests de auth; `GET /api/v1/sesion/perfil` 401 sin token |
| Guards de pantalla | Frontend `src/shared/auth/AuthGuard.tsx`; 8 rutas protegidas; tests |
| Contract tests G7 | `tests/contract/` (JWKS, login, introspección) con `contracts.lock.json`; job `Contract tests` |
| Run de CI | Backend [46191208312](https://github.com/Taller-SW-Web/G3-Chatbot-backend/actions/runs/46191208312) |

## 3. Límites

- No se ejecutó login con credenciales reales en esta auditoría; se verificó el contrato, el código y los tests.
- La prueba de introspección con una sesión real quedó pendiente de coordinación con G7 en el Hito 4.
- #283 (bypass del gateway) y #287 (refresh inválido no limpia cookies) siguen abiertos; no afectan la integración G7 en sí, pero sí la postura de seguridad.

## 4. Conclusión

G7 es una integración **real** y contractualmente cubierta. Para el Hito 6 se puede presentar como “auth real con G7, JWT/JWKS y MFA”, declarando que la prueba de introspección con sesión real no se re-ejecutó en esta auditoría.
