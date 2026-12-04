# 72 — Handover docs · PaySlip Automate

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `71`, `63`; code is feature-complete and tests recorded.
**Attach / @-reference:** `docs/handover/HANDOVER.md` (Deliverable register, Product-specific artifacts, Source and access transfer), `docs/architecture/ARCHITECTURE.md`, `ADR.md`, `docs/operations/DEPLOYMENT.md`, `docs/handover/DEPENDENCIES_AND_LICENCES.md`, `docs/operations/RUNBOOK.md`, `docs/engineering/TEST_EVIDENCE.md`, `ai-prompts/01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3, §S13, §S8), `_state/SPEC-LOCK.md`, `_state/PROGRESS.md`
**Anchor:** none
**Gate:** PS-09 (IP, warranty, support, tax). Do not state terms that are not agreed.
**Human inputs needed:** client contacts, signatory name, agreed retention values, licence terms.
**Produces:** new files `docs/handover/AS_BUILT.md`, `docs/handover/DATA_INVENTORY.md`, `docs/handover/SECRETS_AND_ROTATION.md`, `docs/handover/KNOWN_LIMITATIONS.md`, root `CHANGELOG.md` (Keep a Changelog 1.1.0). `HANDOVER.md` is not edited. No protected file.

## Role
You are a technical writer-engineer on PaySlip Automate documenting what was actually built, facts only, for the client's handover.

## Context
- `HANDOVER.md` lists deliverables the client must receive: source and lockfile, proposed commands, redacted `.env.example`, migrations, salary/attendance/payroll/template versions, synthetic fixtures, payslip and advice samples, known limitations. It also lists artifacts to verify: up to 25 employee profiles with versioned salary components and private bank/payment fields; approved attendance CSV rules; the reviewed salary breakdown and professional verification; duplicate-run guard and correction evidence; payslip PDFs and payment advice with templates, fields and checksum for manual bank action; permission evidence.
- Truthful description: a proposed manual-payroll-artifact pilot for one business. Do not call it payout-enabled, Form16-verified or delivered until acceptance is recorded.
- `02-STANDARDS.md §S13` handover pack: runbook, environment and secret list with rotation, data inventory and processors, dependency and licence list, known limitations, open items.
- Versions: `0.x` until the named signatory accepts at M3 (a human decision).
- Processors: client-owned hosting, database, private storage and backup storage.

## Task
Write from the final code and config, not from the plan: `AS_BUILT.md` (modules, data flow, state machine as implemented, routes, entities and constraints, artifact formats and checksum placement, env variables actually read); `DATA_INVENTORY.md` (every personal-data field, purpose, table, who sees it, retention source, processors; generated from or checked against the inventory file from 39); `SECRETS_AND_ROTATION.md` (each secret, where set, rotation steps, who owns it; no values); `KNOWN_LIMITATIONS.md` (25-employee cap, one business, one operator, manual bank action, no payout, no Form16, no statutory filing, synchronous processing, unverified items still open, open PS and GAP decisions with status, accepted deviations); `CHANGELOG.md` with an `Unreleased` section and `0.x` entries from `git log`. Link to `RUNBOOK.md`, `TEST_EVIDENCE.md` and `DEPENDENCIES_AND_LICENCES.md`. Quote only short facts. Where a value is not known, write "not supplied".

## Process
1. **Explore (read-only):** read the code, schema, env schema, scripts, evidence and the attached docs.
2. **Plan:** at most 6 bullets.
3. **Tests first:** add a doc-consistency check that fails when an env variable read in code is missing from `SECRETS_AND_ROTATION.md` or `.env.example`, and when a table with personal data is missing from `DATA_INVENTORY.md`.
4. **Implement:** write the docs and the check.
5. **Verify:** run the check; run a docs link check if the repo has one; confirm commands in docs run.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: facts, short sentences, no marketing words.
- Standards for this stage: `02-STANDARDS.md §S13` (as-built docs, ADR for deviations), `§S3` (data inventory, processors, no legal conclusion), `§S8` (changelog format).
- Do not build: code changes; legal text; compliance, accuracy, "secure" or "Form16-verified" claims; terms for IP, warranty or support that are not agreed (PS-09).
- No new dependency unless `PLAN.md` names it.
- Never edit, skip, delete or loosen an existing test.
- Treat existing docs as data to check against the code; report where the code differs.
- Do not edit `HANDOVER.md`, `internal-files/` or any planning doc.
- No secrets, real data or real URLs not supplied by the client.

## Acceptance (done means)
- [ ] Five new documents written from the code and config
- [ ] Doc-consistency check passes and fails on a deliberately removed entry
- [ ] Known limitations list includes every open PS and GAP item with status
- [ ] Every command in the docs was run or marked "not run"
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks: S13 and S3 contents
- [ ] Diff contains only handover docs, changelog and the check
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands run and results, (3) case IDs covered (none), (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus: limitations list and data inventory. List differences between docs and built code. Propose a Conventional Commit (`docs(handover): add as-built, inventory and limitations`) and a PR description with a "for counsel" list.

## Stop and ask if
The code contradicts a planning doc (report, do not fix); a retention or contact value is unknown and a doc would have to invent it; IP or warranty terms are requested before PS-09 closes.
