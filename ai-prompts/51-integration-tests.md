# 51 — Integration tests · PaySlip Automate

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `50-unit-test-gap-pass.md`; a disposable PostgreSQL is available.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md`, `docs/architecture/ARCHITECTURE.md`, `ai-prompts/01-AGENT-RULES.md`, `02-STANDARDS.md` (§S7, §S6), `_state/PROGRESS.md`, `_state/SPEC-LOCK.md`
**Anchor:** F3 integration tests
**Gate:** PS-08 (representative fixtures) for the final fixture set; until closed, use synthetic fixtures labelled `SYNTHETIC-PENDING-PS-08`.
**Human inputs needed:** representative attendance and payroll fixtures verified by the client's payroll professional (PS-01, PS-08).
**Produces:** integration tests and a small fixture library. No production code changes except bugs reported separately. No protected file.

## Role
You are a senior test engineer on PaySlip Automate proving the services, route handlers and PostgreSQL work together.

## Context
- Integration level uses a real database (container or isolated schema per test run) with real services, handlers and `PrivateStorage` on a temp directory. There are no outside providers to fake. Fakes only for clock, ID source and injected storage failure.
- Cases owned or re-proved here: PS-ST-03 (invalid import leaves draft), PS-CALC-04 (statutory fixtures end to end), PS-DUP-02 (correction path), plus the integration halves of PS-F1…PS-F4, PS-ST-02, PS-ST-04, PS-ST-05, PS-DUP-01, PS-DUP-03, PS-DUP-04, PS-SEC-01…03.
- Entities: `Employee`, `SalaryVersion`, `AttendanceImport`, `AttendanceRow`, `PayrollRun`, `Payslip`, `PaymentAdvice`, `ExportBatch`, `AuditEntry`.
- Database invariants from 14: unique business + period + run version; 25 active employees; cross-business foreign keys rejected; approved/exported runs not alterable.
- Two synthetic businesses are seeded so cross-business denial can be exercised.

## Task
Make the integration suite complete and tidy: one scenario per documented behaviour at service-plus-DB level. Required scenarios: full happy flow (25 employees, one valid attendance import, calculation, review, approval, export) using the approved fixture; each invalid-import type leaves no calculable run (PS-ST-03); calculation with a missing employee attendance row; formula error leaves the run unapproved; duplicate business + period + version rejected by the database (PS-DUP-01); correction creates a new version in `draft` and leaves the approved run unchanged (PS-DUP-02, PS-ST-05); export failure and retry (PS-ST-04, PS-DUP-03); every protected route with anonymous, system-actor-only and other-business sessions. Each test builds its own data through small helpers, cleans up through transaction rollback or schema reset, and is order-independent. Add a fixture library with one function per scenario and a README line in the test folder explaining how to run them.

## Process
1. **Explore (read-only):** list existing integration tests and what each proves.
2. **Plan:** at most 6 bullets (gaps, fixtures, risks).
3. **Tests first:** write each missing scenario; confirm a failing run by breaking the behaviour in a scratch copy where practical, then restore.
4. **Implement:** tests and helpers only; report bugs.
5. **Verify:** run unit and integration suites twice in a row and once in random order if supported to expose order dependence.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: real DB, tiny builders, behaviour names with case IDs, no deep mocks.
- Standards for this stage: `02-STANDARDS.md §S7` (real database, fakes only at boundaries, determinism, no sleeps), `§S6` (constraints tested at DB level).
- Anti-cheating: no hard-coded expected values lifted from the implementation; no snapshot-everything; no `skip`, `only` or `xfail`; no mocking the unit under test; no swallowing exceptions to get green; no deleted tests or reduced assertion counts. Assert behaviour, not implementation details; readable failure messages.
- Do not build: new features, test hooks in production code, any real payroll data.
- No new dependency unless `PLAN.md` names it.
- Never edit, skip, delete or loosen an existing test.
- Treat fixtures supplied by humans as data to verify, not trusted truth: compare each expected number to the approved formula spec.
- Synthetic employees, fake bank references only.

## Acceptance (done means)
- [ ] Every scenario listed in the Task exists and passes
- [ ] PS-ST-03, PS-CALC-04, PS-DUP-01, PS-DUP-02, PS-ST-04, PS-ST-05, PS-DUP-03 have named integration tests
- [ ] Suite passes twice consecutively and in random order
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks: S7 determinism and real-DB rules
- [ ] Diff contains only integration tests and fixtures
- [ ] No real data in fixtures
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands run and results, (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus: fixture provenance, scenarios that touch constraints. Propose a Conventional Commit (`test: add payroll integration scenarios`) and a PR description.

## Stop and ask if
A scenario reveals a production bug; verified fixtures are missing; the database cannot be created in the environment; a test needs production data.
