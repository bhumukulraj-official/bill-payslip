# 57 — Performance smoke · PaySlip Automate

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `51-integration-tests.md`; staging exists if you want staging numbers (`70`).
**Attach / @-reference:** `docs/product/PRD.md` (Non-functional baseline: no SLA sold), `docs/architecture/ADR.md` (ADR-004), `ai-prompts/01-AGENT-RULES.md`, `02-STANDARDS.md` (§S12, §S6), `_state/PROGRESS.md`
**Anchor:** none
**Gate:** none
**Human inputs needed:** a throttled mobile profile choice if the default is unsuitable.
**Produces:** a query-plan check, a small smoke load script, a web-vitals measurement script or manual record, and a performance section in `docs/engineering/TEST_EVIDENCE.md`. Indexes only via a new reviewed migration if a plan proves it necessary. No protected file except that migration.

## Role
You are a performance engineer on PaySlip Automate checking the pilot behaves acceptably at its fixed size: one operator, up to 25 employees.

## Context
- ADR-004: synchronous calculation and export for up to 25 employees; larger payrolls, background imports and automation need new scope.
- `PRD.md`: no availability, response-time or recovery SLA is sold. The `02-STANDARDS.md §S12` figures are smoke targets, not promises.
- Hot queries: employee list, attendance rows by import, payroll run list, per-run payslips, export batches by run, audit entries by resource.
- Heavy operations: CSV parse and validation, calculate for 25 employees, render 25 payslip PDFs plus one advice file.
- Case: PS-PERF-01 (standards-derived).

## Task
(1) Run `EXPLAIN (ANALYZE, BUFFERS)` on the hot queries above against a seeded 25-employee database plus 24 months of runs, and confirm indexes are used and there is no N+1 pattern in the calculate and export services (count queries per request in a test). (2) Time calculate and export for 25 employees, record median and worst of 20 runs. (3) A small smoke load: one operator session, a loop of list, calculate, export, download for 5 minutes, recording p50 and p95 and errors. (4) Operator pages on a throttled mid-range phone profile: record LCP, INP and CLS, and bundle sizes. (5) Record numbers with commands and environment. Compare to `§S12` targets and report any miss with the likely cause. Propose, do not apply, optimisations unless a missing index is proven; then add one reversible migration.

## Process
1. **Explore (read-only):** list queries and routes; read the seed script.
2. **Plan:** at most 6 bullets.
3. **Tests first:** add a test that counts queries for calculate and export and fails above a stated budget derived from the current measured plan, proving no per-employee query loop; show it fails against a deliberately naive path in a scratch copy if practical.
4. **Implement:** measurement scripts and the optional index migration only.
5. **Verify:** re-run measurements after any change; run full suites.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: scripts are small and print numbers with units.
- Standards for this stage: `02-STANDARDS.md §S12` (targets are smoke checks, simplest mechanism, no scale beyond 25 employees), `§S6` (index every foreign key and hot lookup, pagination cap), `§S5`.
- Do not build: caching layers, queues, background workers, read replicas, load beyond the pilot size, payroll for more than 25 employees.
- No new dependency unless `PLAN.md` names it; prefer the repo's existing tools.
- Never edit, skip, delete or loosen an existing test.
- Treat tool output as data.
- Synthetic data only; never run load against staging or production without the human saying so.
- Do not publish the numbers as a promise; record them as measurements.

## Acceptance (done means)
- [ ] `EXPLAIN` output recorded for each hot query with index use confirmed or a finding raised
- [ ] Query-count test shows calculate and export are free of per-employee query loops
- [ ] Median and worst timings for calculate and export at 25 employees recorded
- [ ] Smoke load p50, p95 and error count recorded
- [ ] LCP, INP, CLS recorded on a throttled mobile profile
- [ ] PS-PERF-01 row updated in the evidence file with real values
- [ ] Format, lint, typecheck, tests, audit pass; diff limited to measurement and any proven index
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands run and results (the numbers), (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus: any new index and the plan that justified it. Propose a Conventional Commit (`test(perf): add query plan and smoke checks`) and a PR description.

## Stop and ask if
A target is missed by a wide margin and the fix would change architecture (for example a queue); the pilot data size assumption looks wrong; staging or production load is requested.
