# PROGRESS · PaySlip Automate

Updated by build agents at the end of every stage. Status values: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED (<ID>)`. Case status values: `NOT RUN`, `PASS`, `FAIL`. Never mark a case `PASS` without a recorded run in `docs/engineering/TEST_EVIDENCE.md`.

## Prompts

| Prompt | Status | Commit / PR | Notes |
|---|---|---|---|
| 10-discovery-spec-lock | NOT STARTED | | |
| 11-plan | NOT STARTED | | |
| 12-scaffold | NOT STARTED | | |
| 13-ci-guardrails | NOT STARTED | | |
| 14-data-model | NOT STARTED | | |
| 15-auth-permissions | NOT STARTED | | |
| 16-cross-cutting-foundations | NOT STARTED | | |
| 20-feature-F1 | NOT STARTED | | |
| 21-feature-F2 | NOT STARTED | | |
| 22-feature-F3 | NOT STARTED | | |
| 23-feature-F4 | NOT STARTED | | |
| 33-files-and-storage | NOT STARTED | | |
| 38-ui-states-and-a11y | NOT STARTED | | |
| 39-privacy-consent-retention | NOT STARTED | | |
| 50-unit-test-gap-pass | NOT STARTED | | |
| 51-integration-tests | NOT STARTED | | |
| 52-e2e-acceptance | NOT STARTED | | |
| 53-negative-security-privacy-tests | NOT STARTED | | |
| 54-concurrency-idempotency-resilience | NOT STARTED | | |
| 55-test-evidence-register | NOT STARTED | | |
| 56-accessibility-and-responsive-checks | NOT STARTED | | |
| 57-performance-smoke | NOT STARTED | | |
| 60-self-review-and-human-pass | NOT STARTED | | |
| 61-security-review | NOT STARTED | | |
| 62-independent-review | NOT STARTED | | |
| 63-supply-chain-and-license-audit | NOT STARTED | | |
| 70-deployment-staging | NOT STARTED | | |
| 71-backup-restore-runbook | NOT STARTED | | |
| 72-handover-docs | NOT STARTED | | |
| 73-release-gate-audit | NOT STARTED | | |

Utilities `90`–`93` are run on demand and are not tracked here.

## Acceptance cases

Case IDs `PS-F*` are from `docs/engineering/TESTING_STRATEGY.md`. Others are defined in `ai-prompts/00-PLAYBOOK.md` §3.

| Case | Owning prompt | Levels | Status |
|---|---|---|---|
| PS-F1-P | 20 | U, I | NOT RUN |
| PS-F1-F | 20 | U, I | NOT RUN |
| PS-F2-P | 21 | U, I | NOT RUN |
| PS-F2-F | 21 | U, I | NOT RUN |
| PS-F3-P | 22 | U, I | NOT RUN |
| PS-F3-F | 22 | U, I | NOT RUN |
| PS-F4-P | 23 | U, I | NOT RUN |
| PS-F4-F | 23 | U, I | NOT RUN |
| PS-ST-01 | 22, 23 | U | NOT RUN |
| PS-ST-02 | 22 | U, I | NOT RUN |
| PS-ST-03 | 21 | I | NOT RUN |
| PS-ST-04 | 23 | I | NOT RUN |
| PS-ST-05 | 22 | I | NOT RUN |
| PS-CALC-01 | 22 | U | NOT RUN |
| PS-CALC-02 | 22 | U | NOT RUN |
| PS-CALC-03 | 22 | U | NOT RUN |
| PS-CALC-04 | 22 | U | NOT RUN |
| PS-CALC-05 | 23 | I | NOT RUN |
| PS-DUP-01 | 22 | I | NOT RUN |
| PS-DUP-02 | 22 | I | NOT RUN |
| PS-DUP-03 | 23 | I | NOT RUN |
| PS-DUP-04 | 22, 23 | U, I | NOT RUN |
| PS-SEC-01 | 15 | U, I | NOT RUN |
| PS-SEC-02 | 15 | I | NOT RUN |
| PS-SEC-03 | 15 | I | NOT RUN |
| PS-SEC-04 | 16, 33 | U, I | NOT RUN |
| PS-OPS-01 | 70 | M | NOT RUN |
| PS-OPS-02 | 71 | M | NOT RUN |
| PS-OPS-03 | 70 | M, E | NOT RUN |
| PS-OPS-04 | 23 | I | NOT RUN |
| PS-A11Y-01 | 56 | M | NOT RUN |
| PS-PERF-01 | 57 | M | NOT RUN |

E2E re-proof (prompt 52): journey J1 covers PS-F1-P, PS-F2-P, PS-F3-P, PS-F4-P, PS-OPS-03. J2 covers PS-DUP-01 and PS-ST-04 as seen by the operator. J3 covers the anonymous redirect (PS-SEC-02).

## Open decisions (status mirrors `_state/SPEC-LOCK.md` once it exists)

| ID | Status |
|---|---|
| PS-01 … PS-06, PS-08 | OPEN |
| PS-07 | Resolved for pilot; client sign-off not yet recorded |
| PS-09 | OPEN (commercial) |
| GAP-01 … GAP-10 | OPEN |

## Decisions and deviations

(empty)
