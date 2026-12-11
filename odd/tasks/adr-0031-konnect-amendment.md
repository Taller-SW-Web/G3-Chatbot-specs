# ADR-0031 amendment: API Management with Kong Konnect

Refs: specs#157 (specs#158 duplicate), backend#323 / PR backend#324, frontend#234 / PR frontend#235.

## Objective

Align the architecture specs with the API Management decision requested after the Hito 5
presentation, so the code PRs backend#324 and frontend#235 can merge (AGENTS.md rule 1).

## Problem

ADR-0031 still describes Kong OSS DB-less as the only gateway mode. The implemented code
adds a hybrid Data Plane connected to the Kong Konnect Control Plane (Developer Portal,
consumers/API keys, Analytics) with `GATEWAY_MODE=dbless` as default and rollback.

## Scope (authorized)

- Amend `docs/arquitectura/adr/ADR-0031-api-gateway-kong-oss.md` (status, amendment section).
- Update `docs/arquitectura/final.md`, `docs/arquitectura/c4.md`,
  `docs/arquitectura/adr/README.md` and `docs/arquitectura/README.md` where they describe the gateway.
- Out of scope: historical evidence docs (`evidencia-hito-*`, audits), production evidence
  (Developer Portal URL, Analytics) — pending until deployment.

## Constraints

- Neutral professional Spanish, consistent with existing ADRs; no voseo.
- Do not change past decisions or evidence; amend, do not rewrite history.
- No secrets, certificates or tenant IDs.

## Tasks

- [x] T1 Amend ADR-0031 (route: delegated writer, trigger: 2+ non-trivial files)
- [x] T2 Update final.md, c4.md and both READMEs (same writer)
- [x] T3 Structural readback by parent (diff reviewed; `git diff --check` clean; no voseo)
- [x] T4 Commit 882a34c and PR specs#170 (reviewer Ankarmin)
- [x] T5 After deployment: Developer Portal URL and Analytics/consumer evidence (#157 item 3), recorded in ADR-0031 and final.md with screenshots in docs/arquitectura/capturas/

## Acceptance criteria

- ADR-0031 and architecture docs consistent with backend#324 and frontend#235.
- X-Gateway-Secret injection in Konnect mode stated as mandatory.
- Rollback paths (konnect → dbless, gateway → direct backend) documented.

## Progress

- Worktree `../wt-specs-adr-0031-konnect`, branch `docs/adr-0031-konnect` from origin/development 37f6660.
- Writer (2026-12-09): T1 and T2 done. Files: ADR-0031 (status + amendment section), adr/README.md (index row), final.md (diagram, components, status table, ADR list), c4.md (gateway note, deployment node and table), arquitectura/README.md (final.md row). Commit pending user confirmation.
- 2026-12-10: specs#170 merged (6315bd9). Konnect activated in production (decK sync, Railway `GATEWAY_MODE=konnect`, Vercel `GATEWAY_API_KEY`, key-auth on /api/v1). T5 evidence recorded on branch `docs/157-konnect-evidence`.
