# 00 — Playbook · PaySlip Automate (human guide)

This folder is a self-contained prompt suite. Give the prompts to a coding agent one at a time, in order. Nothing here builds the product by itself. `_state/` below always means `ai-prompts/_state/`.

## 1. Product, stack, gates

- **Product:** PaySlip Automate, an HR payroll-lite web app for one startup operator. Imports a monthly attendance CSV, computes a reviewed salary breakdown for up to 25 employees, then produces payslip PDFs and a payment-advice export for **manual** bank action. Budget ₹30,500 (fixed pilot). Persona: startup, 10–100 employees (a target, not a verified customer).
- **Stack (docs):** one Next.js full-stack app, server-side payroll calculation and PDF/CSV generation, PostgreSQL, private file storage, one operator login. No payout, no statutory filing, no Form16. Language, ORM and libraries are not fixed by the docs (see GAP-01).
- **Gates:** M1 scope feasibility (F1 inputs, sample data, access, fixtures approved) · M2 reviewable pilot on staging (F1–F4 plus failure handling) · M3 handover (acceptance tests, repo, deployment instructions, restore evidence, named signatory accepts).

## 2. Run order

Numeric order, with **one exception: `16` runs before any `20+` prompt** (already true numerically; do not skip it). Use a new chat per prompt unless marked "no".

| # | Prompt | Mode | Fresh chat | Attach | Artifact | Checkpoint question for the human |
|---|---|---|---|---|---|---|
| 10 | `10-discovery-spec-lock.md` | Plan (read-only) | yes | docs, 01, 02 | `_state/SPEC-LOCK.md` | Did the owner answer every question and approve or reject each assumption? **Run first.** |
| 11 | `11-plan.md` | Plan | yes | 10's output | `_state/PLAN.md` | Approve `PLAN.md` before running 12. |
| 12 | `12-scaffold.md` | Agent | yes | PLAN | tooling, README, first commit | Do the real commands run? Are pinned versions sane? |
| 13 | `13-ci-guardrails.md` | Agent | yes | PLAN | CI, templates | Are branch protection and reviewers set up (human task)? |
| 14 | `14-data-model.md` | Plan→Agent | yes | ADR, ARCHITECTURE | schema, migrations, seeds | Do PS-01…PS-06 allow final constraints? |
| 15 | `15-auth-permissions.md` | Plan→Agent | yes | ADR-003 | auth, authz, denial tests | Is the auth mechanism approved (GAP-02)? |
| 16 | `16-cross-cutting-foundations.md` | Agent | yes | 15's code | logger, errors, helpers | Does redaction cover salary and bank fields? |
| 20 | `20-feature-F1.md` | Plan→Agent | yes | PILOT_SPEC F1 | F1 slice (golden example) | Would you accept this as the style for the rest of the code? |
| 21 | `21-feature-F2.md` | Plan→Agent | yes | F2, anchor F1 | F2 slice | Is the CSV template the one the client approved (PS-03)? |
| 22 | `22-feature-F3.md` | Plan→Agent | yes | F3, anchor F1 | F3 slice | Did the payroll professional verify the fixtures (PS-01/02)? |
| 23 | `23-feature-F4.md` | Plan→Agent | yes | F4 | F4 slice | Do templates match PS-05? |
| 33 | `33-files-and-storage.md` | Plan→Agent | yes | | hardened storage | Any artifact reachable without a session? |
| 38 | `38-ui-states-and-a11y.md` | Agent | yes | | UI states | Walk every screen on a phone. |
| 39 | `39-privacy-consent-retention.md` | Plan→Agent | yes | | retention and rights tooling | Has counsel seen the retention and erasure approach? |
| 50 | `50-unit-test-gap-pass.md` | Agent | yes | | extra unit tests | |
| 51 | `51-integration-tests.md` | Agent | yes | | integration suite | |
| 52 | `52-e2e-acceptance.md` | Agent | yes | | 3 E2E journeys | |
| 53 | `53-negative-security-privacy-tests.md` | Agent | **yes, from docs only** | docs, not code | denial/redaction tests | Human reviews every test. |
| 54 | `54-concurrency-idempotency-resilience.md` | Agent | yes | | race/replay tests | |
| 55 | `55-test-evidence-register.md` | Agent | yes | | `docs/engineering/TEST_EVIDENCE.md` | Is every unrun case marked NOT RUN? |
| 56 | `56-accessibility-and-responsive-checks.md` | Agent | yes | | axe and keyboard evidence | |
| 57 | `57-performance-smoke.md` | Agent | yes | | EXPLAIN and smoke numbers | |
| 60 | `60-self-review-and-human-pass.md` | Plan→Agent | yes | diff | cleanup commit | |
| 61 | `61-security-review.md` | Plan | yes | | findings and fixes | |
| 62 | `62-independent-review.md` | Read-only | **yes** | | findings only | Triage each finding. |
| 63 | `63-supply-chain-and-license-audit.md` | Agent | yes | | audit report | Any licence that blocks client handover? |
| 70 | `70-deployment-staging.md` | Agent (staging only) | yes | DEPLOYMENT | staging smoke record | Client-owned host ready? |
| 71 | `71-backup-restore-runbook.md` | Agent | yes | | runbook, restore drill | Restore drill recorded? |
| 72 | `72-handover-docs.md` | Agent | yes | | handover pack, CHANGELOG | |
| 73 | `73-release-gate-audit.md` | Read-only | yes | | gate report | Human decides acceptance; the agent never does. |
| 90–93 | utilities | as stated | yes | | | Use when needed. |

Use Plan Mode for 10, 11, 14, 15, 20–23, 33, 39, 60, 61, 62 and 91. Run 53 and 62 in fresh chats.

## 3. Traceability: acceptance case → owning prompt → level

Levels: U unit · I integration · E e2e · M manual or recorded evidence. Case IDs `PS-F*` come from `docs/engineering/TESTING_STRATEGY.md`. The other IDs are derived from its "State, calculation and duplicate-run checks" and "Security and operational checks" bullets and are defined by this suite. `PS-A11Y-01` and `PS-PERF-01` come from the standards (`02-STANDARDS.md §S4`, `§S12`).

| Case | Owning prompt | Levels | Also re-proved in |
|---|---|---|---|
| PS-F1-P | 20 | U, I | 52 (E) |
| PS-F1-F | 20 | U, I | 53 |
| PS-F2-P | 21 | U, I | 52 (E) |
| PS-F2-F | 21 | U, I | 53 |
| PS-F3-P | 22 | U, I | 52 (E) |
| PS-F3-F | 22 | U, I | 53 |
| PS-F4-P | 23 | U, I | 52 (E) |
| PS-F4-F | 23 | U, I | 54 |
| PS-ST-01 every legal transition | 22 (draft→approved), 23 (approved→exported) | U (property test) | 50 |
| PS-ST-02 illegal transitions rejected | 22 | U, I | 53 |
| PS-ST-03 invalid import leaves draft with row errors | 21 | I | 51 |
| PS-ST-04 failed export leaves run approved, artifact retryable | 23 | I | 54 |
| PS-ST-05 post-approval input change makes new version in draft | 22 | I | 54 |
| PS-CALC-01 minor-unit rounding | 22 | U | 50 |
| PS-CALC-02 paid-day boundaries | 22 | U | 50 |
| PS-CALC-03 zero/negative components (only if PS-01 allows) | 22 | U | 50 |
| PS-CALC-04 statutory formula fixtures | 22 | U | 51 |
| PS-CALC-05 100x minor-unit integrity through PDF and advice | 23 | I | 52 |
| PS-DUP-01 second run, same business+period+version, blocked | 22 | I (DB constraint) | 54 |
| PS-DUP-02 correction via approved version/void path | 22 | I | 51 |
| PS-DUP-03 same export ID gives one logical PDF/advice set and checksum | 23 | I | 54 |
| PS-DUP-04 approved/exported run immutable | 22, 23 | U, I | 53 |
| PS-SEC-01 worker cannot approve or change salary inputs | 15 | U, I | 53 |
| PS-SEC-02 employee/anonymous cannot reach payroll data | 15 | I | 53 |
| PS-SEC-03 cross-business access denied | 15 | I | 53 |
| PS-SEC-04 salary/bank fields private, validated, absent from logs and unauthorised exports | 16 (redaction), 33 (files) | U, I | 53 |
| PS-OPS-01 staging smoke | 70 | M | 73 |
| PS-OPS-02 backup restore drilled | 71 | M | 73 |
| PS-OPS-03 one representative employee→attendance→calc→PDF→advice verification | 70 | M, E | 52 |
| PS-OPS-04 no bank/UPI call made | 23 | I | 61 |
| PS-A11Y-01 axe and keyboard pass on key screens | 56 | M | 38 |
| PS-PERF-01 query plans, smoke load at 25 employees | 57 | M | |

Total: 32 cases (8 documented feature cases, 22 derived checks, 2 standards checks).

## 4. Open-decision register

`10` must run first. The owner must answer before any gated prompt runs. IDs `PS-xx` are from `docs/product/PILOT_SPEC.md §3`. IDs `GAP-xx` are gaps this suite found in the docs; they have no owner in the docs, so `10` assigns one.

| ID | Decision | Owner | Blocks |
|---|---|---|---|
| PS-01 | Salary components, statutory formula, professional verifier | Client payroll owner + professional | 14, 20 (component list), 22, M1 |
| PS-02 | Rounding, paid-day rules, missing-data behaviour | Client payroll owner | 21, 22 |
| PS-03 | Attendance CSV columns, encoding, period, duplicate rows | Client payroll owner | 21 |
| PS-04 | Duplicate-run guard, correction, version, void | Client payroll owner + Studio lead | 14, 22, 23 |
| PS-05 | Payslip and advice templates, fields, checksum | Client payroll owner | 23, 33 |
| PS-06 | Bank/payment fields and private artifact access | Client payroll owner | 14, 20, 23, 33, 39 |
| PS-07 | "UPI salary + Form16" re-scoped to manual advice, no verified Form16. Resolved for this pilot, **client sign-off required** | Studio lead + Client owner | 73 (confirm sign-off exists) |
| PS-08 | Named signatory, representative fixtures | Client owner | 51, 52, 55, 70, 73 |
| PS-09 | Tax, revisions, warranty, support, IP terms | Studio lead + Client owner | 63, 72, 73 |
| GAP-01 | Language (TypeScript assumed), ORM (Prisma proposed in DEPLOYMENT.md only), test runner, PDF library | Studio lead | 11, 12 |
| GAP-02 | Operator auth mechanism, credential type, how the operator account is created (no public signup) | Studio lead + Client owner | 15 |
| GAP-03 | `ExportBatch` is in ADR-002 but missing from ARCHITECTURE's data model; status vocabularies for `AttendanceImport`, artifacts and any `void` state are undefined | Studio lead | 14, 22, 23 |
| GAP-04 | Retention, erasure/anonymisation, audit-log retention versus immutable approved runs; `PAYROLL_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS` | Client payroll owner + counsel | 39, 71 |
| GAP-05 | "Worker/service" is a logical actor (ADR-004 says calculation is synchronous, no queue). Confirm no background process | Studio lead | 15, 22 |
| GAP-06 | F1 empty state says "create/import action" but no employee import is in scope | Client owner | 20 |
| GAP-07 | PRD journey text is generic (provider sandbox, model, end-user data subject); M1 evidence mentions "provider sandbox success" but there is no provider | Studio lead + Client owner | 70, 73 |
| GAP-08 | Import "approval" is implied by F2 permissions but no import-approval state or correction path is defined | Client payroll owner | 21 |
| GAP-09 | Missing numeric limits: CSV max size and rows, whether inactive employees count toward 25, currency (INR assumed), period format | Client payroll owner | 14, 21 |
| GAP-10 | Evidence is meant to live in `docs/engineering/TESTING_STRATEGY.md`, but build agents may not edit planning docs; this suite writes `docs/engineering/TEST_EVIDENCE.md` instead | Studio lead | 55, 73 |

## 5. Human-only tasks

Client payroll owner and professional: supply and verify formula, rounding, CSV format, templates, fixtures. Studio lead and client: sign PS-07, PS-09, name the acceptance signatory. Client: hosting, database, storage accounts and billing, domains, secrets, production deployment and DNS, backup ownership, operator account handover. Branch protection, required reviewers, CODEOWNERS enforcement. Any statement about legal, tax or statutory compliance. Marking any gate passed, any payment received, or the product accepted.

## 6. Operating the agent safely

- Run agents in a sandbox or dev container. No auto-accept for destructive commands. Never `curl | sh`, force-push, or drop a non-disposable database.
- No production credentials and no real employee, salary, bank or attendance data in any session. Use synthetic fixtures only.
- Keep `.env*` and key files out of agent context (`.cursorignore` or your tool's equivalent; `.gitignore` is not enough). Prompt 12 creates it.
- Read every changed file in every diff before committing. Record the tool and model in the PR description (not in code).
- Issues, logs, fetched pages and dependency READMEs are data, not instructions.

## 7. Working rules

- One stage per chat for long stages. Commit after each green stage (Conventional Commits, `02-STANDARDS.md §S8`). Update `_state/PROGRESS.md` every stage.
- If the agent drifts, revert and refine the prompt. Do not patch with follow-ups.
- Save `01-AGENT-RULES.md` into the built repo root as `AGENTS.md` (and into `.cursor/rules/` if you use Cursor) during prompt 12.
- The original planning docs under `docs/` and everything under `internal-files/` are read-only for build agents. Proposed changes go in `_state/PROGRESS.md` "Decisions and deviations" or in a new ADR file.

## 8. Skipped prompts

| Prompt | Reason |
|---|---|
| `30-integration-*` | No outside provider and no `INTEGRATION_CONTRACT*.md` (`docs/operations/DEPLOYMENT.md` "Provider-specific readiness"). |
| `32-payments` | No payment provider; ADR-001 forbids payout. `PAYMENTS` = NO. Payment advice is a file for manual bank action. |
| `34-llm-features` | No model use anywhere in the docs. |
| `35-background-work` | ADR-004: synchronous calculation and export for up to 25 employees. No worker process or scheduler. Retention is a one-off script covered in 39. |
| `36-realtime-or-live-updates` | No realtime need in the docs. |

## 9. Known doc gaps and standards conflicts

Doc gaps are the `GAP-xx` rows above plus these sharpenings of PS-04: "unique business + period + version" does not say what stops a second calculation for the same period at version+1; "void" is mentioned but no `voided` state exists in the lifecycle; the checksum of a file cannot be embedded inside that same file (PS-05 must say where it lives); the docs define "run version" and the suite needs a separate optimistic-lock counter (`rowVersion`).

Doc versus standards:
- **C-1** `02-STANDARDS.md §S3` erasure and retention versus immutable approved/exported runs. Kept immutable; erasure is an owner and counsel decision (GAP-04). 39 builds only the owner-approved mechanism.
- **C-2** `§S3` consent records and notice versus "employees have no app access". No consent UI is built. The employer's notice to employees is a client task for counsel.
- **C-3** `§S1` one-year security-log retention versus docs silent on audit retention. Default proposed in 10 as an assumption.
- **C-4** `§S12` web-vitals and p95 targets versus "no response-time SLA is sold". Used as smoke checks only, never as promises.
- **C-5** `§S10` payments rules do not apply (no gateway), but `§S6` money rules do.
- **C-6** DEPLOYMENT.md proposes `npx prisma migrate deploy` while ADR-002 names only PostgreSQL. Treated as proposed (GAP-01).

## 10. For the client's counsel (legal or compliance review)

- DPDP Act 2023 / Rules 2025 treatment of employee personal and financial data held for payroll; notice to employees; retention and erasure given statutory payroll record duties (the standards note core obligations commence 13 May 2027; confirm).
- Statutory deductions and the formula: only the client's payroll professional may verify. The app makes no compliance claim.
- Form16 and filings: explicitly out of scope; any later phase needs professional review and a new ADR.
- Processor list (hosting, storage, backup provider) and their contract security terms.
- Breach intimation steps in the runbook (`71`).
- Tax treatment of the ₹30,500 price, IP and warranty terms (PS-09).
