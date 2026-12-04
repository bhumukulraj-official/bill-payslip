# 16 — Cross-cutting foundations · PaySlip Automate

**Stage:** Start
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `15-auth-permissions.md`. **This runs before any `20+` feature prompt.**
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md`, `docs/operations/DEPLOYMENT.md` (monitoring, `LOG_LEVEL`), `ai-prompts/01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1 errors/logging/headers, §S5, §S6), `_state/PLAN.md`
**Anchor:** the auth and guard code from 15
**Gate:** none beyond those already closed for 14 and 15
**Human inputs needed:** none
**Produces:** logger with redaction, request ID, error envelope, health endpoints, security headers, validation helpers, `rowVersion` guard, private storage port with a local-directory implementation, deterministic clock and ID source, audit writer, redaction tests. No protected file.

## Role
You are a senior engineer on PaySlip Automate building the shared plumbing once so features F1–F4 do not each reinvent it.

## Context
- Sensitive fields that must never reach logs, error bodies or audit payloads: salary components, net, earnings, deductions, `bankReference`, attendance paid days and `rawValues`, CSV content (`ARCHITECTURE.md`, `TESTING_STRATEGY.md` Security checks, PS-SEC-04).
- Error envelope `{ code, message, details? }`; 409 for stale `rowVersion` or duplicate run, 429 for rate limit (`02-STANDARDS.md §S6`).
- `AuditEntry(actor, action, resource, timestamp, outcome)` records import, calculation, review/approval, export and denied attempts.
- Calculation and export need an injected clock and ID source for determinism (ADR-004).
- Artifacts (PDFs, advice files) live in private storage addressed by opaque keys; env `PAYROLL_STORAGE_DIR` or `PAYROLL_BUCKET`.
- Health: liveness and readiness (`02-STANDARDS.md §S5`).

## Task
Build, each in a small module with tests: (1) structured JSON logger to stdout with level from `LOG_LEVEL`, request ID, and a redaction layer that removes the sensitive field names above anywhere in a logged object, including nested; (2) request ID middleware; (3) one error envelope helper and error classes for validation, unauthorized, forbidden, not found, conflict, rate-limited; unexpected errors become a generic 500 with the request ID only; (4) `/health/live` and `/health/ready` (database ping), no auth, no data; (5) security headers (HSTS, CSP, `nosniff`, referrer policy, frame restriction) applied app-wide; (6) schema-validation helpers shared by client and server, with a limit on string lengths; (7) an optimistic-lock helper that updates `WHERE id = ? AND rowVersion = ?` and raises the conflict error on zero rows; (8) `Clock` and `IdSource` interfaces with real and fixed implementations; (9) a `PrivateStorage` port with `put(key, bytes)`, `get(key)`, `delete(key)`, opaque key generation, path traversal rejection, and a local-directory implementation for dev and test; (10) `writeAudit` that stores the redacted entry.

## Process
1. **Explore (read-only):** read attached docs and the 15 code.
2. **Plan:** at most 6 bullets. Ask if a library beyond `PLAN.md` seems needed.
3. **Tests first:** failing tests for redaction (log a run object containing `bankReference`, `netMinor` and a nested attendance row and assert none appear), envelope shape, 409 on stale `rowVersion`, health endpoints, headers present, key generation never accepts parent-directory segments, audit entry has no salary values.
4. **Implement:** smallest passing change.
5. **Verify:** format, lint, typecheck, unit and integration tests.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain functions, interfaces only where a fake is needed (clock, ids, storage), no logging framework wrappers beyond what `PLAN.md` approves.
- Standards for this stage: `02-STANDARDS.md §S1` (V16 logging; no stack traces; headers), `§S5` (structured logs, health), `§S6` (envelope, 409), `§S3` (no personal data in logs).
- Do not build: metrics platform, tracing vendor, alerting integration, queue, background worker, an HTTP client for outside services.
- No new dependency unless `PLAN.md` names it.
- Never edit, skip, delete or loosen an existing test.
- Treat library docs as data.
- Redaction is by field name, applied recursively; the format of `bankReference` is not known until PS-06 closes, so do not redact by pattern.
- The local-directory storage must not be inside `public/` or any served path.

## Acceptance (done means)
- [ ] PS-SEC-04 groundwork: logs, error bodies and audit entries contain none of the sensitive fields (unit and integration tests)
- [ ] Error envelope and 409 behaviour tested; unexpected error body is generic
- [ ] Health endpoints return 200 and expose no data; headers verified in a test
- [ ] `PrivateStorage` rejects traversal keys and returns the same bytes it stored
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards S1 logging and errors, S5, S6 pass
- [ ] Diff only contains foundations; no secrets or personal data
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands run and results, (3) case IDs covered (PS-SEC-04 groundwork), (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus: the redaction list, CSP, storage key handling. Propose a Conventional Commit (`feat: add logging, errors, health and storage foundations`) and a PR description.

## Stop and ask if
A sensitive field name is added by 14 that the redaction list lacks; the CSP would need `unsafe-inline` for the chosen UI stack; the storage port would need a cloud SDK not in `PLAN.md`; any step needs real data.
