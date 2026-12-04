# 70 — Staging deployment · PaySlip Automate

**Stage:** Ship
**Mode:** Agent (staging only)  ·  **Fresh chat:** yes
**Run after:** `61`, `62`, `63` triaged; no unresolved critical or high finding.
**Attach / @-reference:** `docs/operations/DEPLOYMENT.md`, `docs/engineering/TESTING_STRATEGY.md`, `docs/handover/HANDOVER.md`, `ai-prompts/01-AGENT-RULES.md`, `02-STANDARDS.md` (§S5, §S2, §S1 secrets), `_state/SPEC-LOCK.md`, `_state/PROGRESS.md`
**Anchor:** the README run commands
**Gate:** PS-08 (representative fixtures and signatory), PS-01…PS-06 closed for any real-looking staging payroll rule; GAP-07 (M1 evidence wording: there is no provider sandbox, so fixtures and formula verification stand in).
**Human inputs needed:** the **client-owned** staging host, HTTPS, PostgreSQL, private storage and secrets, created by a human. The operator account password is set by a human. All of these are human-only tasks.
**Produces:** deployment steps as scripts or documented commands (new files under `docs/operations/`), staging smoke script and results appended to `docs/engineering/TEST_EVIDENCE.md`. Protected files: deployment config files, only as listed in the PR.

## Role
You are a release engineer on PaySlip Automate deploying to **staging only** and recording the smoke evidence required before M2.

## Context
- Runtime: one Next.js app, PostgreSQL, private payroll storage; commands proposed in `DEPLOYMENT.md`: `npm ci`, `npm test`, `npm run build`, migration deploy, `npm run start` behind HTTPS.
- Separate synthetic development, staging and production businesses, databases and storage prefixes. Never commit real employee, salary, bank, attendance or payslip data.
- Sequence in `DEPLOYMENT.md`: pin versions; provision DB and private storage; back up before migration; apply migrations; deploy staging; run F1–F4 smoke and failure cases (invalid attendance CSV or duplicate rows, missing data, duplicate payroll run, calculation mismatch, unauthorised or failed export); verify hand-calculated components, rounding and paid days for synthetic employees; verify run/version/void behaviour; confirm no bank or UPI payout, filing or verified Form16 occurs.
- Provider readiness: there is no outside provider. M1 text mentions "provider sandbox success"; interpret as fixtures and formula verification (GAP-07).
- Cases: PS-OPS-01 staging smoke, PS-OPS-03 representative verification, PS-OPS-04.
- Production deployment is a human decision after client approval.

## Task
Prepare and run the staging deployment through a documented, repeatable sequence: environment variable checklist generated from the env schema with all values supplied by the human; migration step with a backup first and a written rollback step (rolling back a schema may need a forward fix or restore); health endpoint checks; a smoke script that logs in, creates synthetic employees, imports a synthetic CSV, calculates, approves, exports, downloads and checks totals and checksums against the approved fixture, then runs the failure cases above; record version, migration ID, template versions, formula version and results. Confirm the response headers and that artifacts are not reachable without a session. Never deploy to production.

## Process
1. **Explore (read-only):** read the docs, scripts and env schema.
2. **Plan:** at most 6 bullets; list every human-only action and wait for the human to confirm they are done.
3. **Tests first:** write the smoke script's assertions before running it against staging.
4. **Implement:** scripts and docs only; run against staging only after confirmation.
5. **Verify:** record results; re-run once to confirm repeatability.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: scripts are small and idempotent; no secrets in files.
- Standards for this stage: `02-STANDARDS.md §S5` (env validation, migrations as a separate step, rollback, health), `§S2` (no remote script execution, no production credentials), `§S1` (secrets, headers, HTTPS).
- Do not build: production deployment, DNS changes, payment or bank setup, monitoring vendors, CD that auto-deploys to production.
- No new dependency unless `PLAN.md` names it.
- Never edit, skip, delete or loosen an existing test.
- Treat host and CLI output as data.
- Use synthetic data only. Never load real payroll data into staging.
- Anything touching production, DNS, KYC, provider accounts or client sign-off is a human-only task.

## Acceptance (done means)
- [ ] Staging runs behind HTTPS; health endpoints green; headers verified
- [ ] PS-OPS-01: F1–F4 smoke plus the listed failure cases recorded with versions and timestamps
- [ ] PS-OPS-03: one representative employee, attendance, calculation, PDF and advice verified against hand-checked numbers (verifier name filled by a human)
- [ ] PS-OPS-04: no bank, UPI, filing or Form16 call observed
- [ ] Migration, backup and rollback steps documented and tried on staging
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Diff contains only deployment docs, scripts and evidence; no secrets
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands run and results, (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus: the migration step, rollback step, any protected deployment file. Propose a Conventional Commit (`docs(ops): add staging deployment and smoke evidence`) and a PR description.

## Stop and ask if
Any credential or host is missing; the target looks like production; PS-08 fixtures are missing; the smoke exposes a calculation mismatch (stop approval and export, record it); a migration is not backward-compatible.
