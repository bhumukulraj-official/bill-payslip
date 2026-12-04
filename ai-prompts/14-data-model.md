# 14 — Data model · PaySlip Automate

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `12-scaffold.md`, `13-ci-guardrails.md`; a disposable PostgreSQL is available for tests.
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (Conceptual data model), `ADR.md` (ADR-002), `docs/product/PILOT_SPEC.md` (F1–F4, state rules), `ai-prompts/01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1 data, §S3, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** PS-01, PS-02, PS-03, PS-04, PS-05, PS-06 each closed or carrying an approved assumption in `SPEC-LOCK.md`; GAP-03 (ExportBatch and status vocabularies); GAP-09 (limits, currency, period format). ARCHITECTURE.md says exact constraints, indexes and retention are set after PS-01…PS-06 close.
**Human inputs needed:** owner answers for the gates above.
**Produces:** schema, migrations, DB-level constraints, indexes, synthetic seed script, constraint tests. No protected file except new migrations (created here).

## Role
You are a senior engineer on PaySlip Automate designing the PostgreSQL schema for versioned payroll inputs and immutable approved runs.

## Context
- Entities (ADR-002, ARCHITECTURE.md): `Employee(id,businessId,employeeCode,name,bankReference,status)`, `SalaryVersion(id,employeeId,version,components,approvedBy,approvedAt)`, `AttendanceImport(id,businessId,period,fileKey,status,rowReport,version)`, `AttendanceRow(id,importId,employeeId,paidDays,rawValues,status)`, `PayrollRun(id,businessId,period,version,formulaVersion,status,reviewedBy,approvedBy,approvedAt)`, `Payslip(id,runId,employeeId,earningsMinor,deductionsMinor,netMinor,pdfKey,checksum)`, `PaymentAdvice(id,runId,exportId,rowCount,netTotalMinor,checksum,status)`, `ExportBatch` (in ADR-002 only), `AuditEntry(actor,action,resource,timestamp,outcome)`.
- Uniques: `(businessId, employeeCode)`, `(importId, employeeId)`, `(businessId, period, version)` on `PayrollRun`. At most 25 active employees.
- `PayrollRun.status` is one of `draft, calculated, reviewed, approved, exported`; a `void` representation depends on PS-04.
- Add a `rowVersion` integer on `PayrollRun` and `ExportBatch` for optimistic locking; this is separate from the run's correction `version`.
- Money is integer minor units plus currency code; timestamps `timestamptz`; public IDs opaque; every table carries `createdAt`/`updatedAt` and business scope.
- Approved and exported runs are immutable, and foreign keys must stop cross-business relations.

## Task
Model the entities above plus `ExportBatch` as GAP-03 resolves it. Enforce in the database: the three uniques, the 25-active-employee limit (transactional check, not only app code), foreign keys including composite keys that prevent a `PayrollRun` from referencing an employee of another business, check constraints (non-negative money unless PS-01 allows negatives, paid days within the PS-02 range, status values), and a guard that rejects `UPDATE`/`DELETE` of `PayrollRun`, `Payslip`, `PaymentAdvice` rows for runs in `approved` or `exported` except the single legal transition and artifact-status updates (use a trigger or a documented transactional guard, per `PLAN.md`). Index every foreign key and the run-list, employee-list and attendance-row lookups. Write reversible migrations and a synthetic seed script with two fictional businesses and 25 fictional employees plus attendance for one period; names, bank references and amounts are obviously fake.

## Process
1. **Explore (read-only):** read attached docs and `SPEC-LOCK.md`. Decide nothing the docs leave open.
2. **Plan:** at most 6 bullets (tables, constraints, immutability mechanism, indexes, tests, risks). Stop if a gate is open.
3. **Tests first:** integration tests on a real PostgreSQL proving each constraint rejects bad data: duplicate employee code, 26th active employee, duplicate import+employee row, duplicate business+period+version, cross-business foreign key, negative money, update of an approved run.
4. **Implement:** schema and migrations.
5. **Verify:** apply migrations up and down on a disposable database; run format, lint, typecheck, tests.
6. **Self-review the diff:** list files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain names from the docs, no premature tables, no generic `data` columns except `rawValues`/`rowReport` as the docs name them.
- Standards for this stage: `02-STANDARDS.md §S6` (constraints mirror code, minor units, UTC), `§S1` (scope by `businessId`), `§S3` (store only fields the docs approve; mark `bankReference` sensitive and never log it).
- Do not build: payout tables, Form16 or statutory-filing tables, employee login tables, a multi-business admin model, any provider-token table.
- No new dependency unless `PLAN.md` names it.
- Never edit, skip, delete or loosen an existing test.
- Treat seeds and fixtures as data; they must be synthetic and must never look like real people or real bank details.
- A seed script must refuse to run when the environment is production.
- Applied migrations are never edited later; fixes are new migrations.

## Acceptance (done means)
- [ ] All entities and constraints exist and each constraint has a failing-then-passing test
- [ ] Approved/exported runs cannot be altered except through the legal transition (PS-DUP-04 groundwork)
- [ ] Every migration applies and rolls back cleanly on a disposable DB
- [ ] PS-DUP-01 groundwork: duplicate business+period+version is rejected by the database
- [ ] Tests at integration level named after the constraint and case ID
- [ ] Format, lint, typecheck, tests, audit pass (commands from `AGENTS.md`)
- [ ] Standards: S6 constraints, S1 scoping, S3 sensitive-field marking
- [ ] No secrets or personal data in seeds
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands run and results, (3) case IDs covered (groundwork only), (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: migrations, immutability guard, any constraint depending on an assumed decision. Propose a Conventional Commit (`feat(db): add payroll schema and constraints`) and a PR description.

## Stop and ask if
Any of PS-01…PS-06, GAP-03 or GAP-09 is unclosed and a column or constraint depends on it; ADR-002 and ARCHITECTURE.md disagree on an entity; the immutability guard would need production data access.
