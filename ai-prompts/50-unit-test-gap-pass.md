# 50 — Unit test gap pass · PaySlip Automate

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `20`–`23`, `33`, `38`, `39` merged; coverage tooling from 12 works.
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/product/PILOT_SPEC.md` (State and action rules), `ai-prompts/01-AGENT-RULES.md`, `02-STANDARDS.md` (§S7), `_state/PROGRESS.md`, the coverage report
**Anchor:** the F3 unit tests (state machine and calculation)
**Gate:** none new. Fixtures for PS-CALC-04 must come from the approved ones in `_state/SPEC-LOCK.md`.
**Human inputs needed:** none
**Produces:** additional unit tests only. No production code changes except a bug fix proven by a failing test (reported separately). No protected file.

## Role
You are a senior test engineer on PaySlip Automate finding untested payroll logic and covering it with fast, behaviour-based unit tests.

## Context
- Unit level owns pure logic: salary calculation, rounding, paid-day maths, CSV parsing and validation, run state transitions, advice totals and checksum, authorization table, employee validators, `nextSalaryVersion`, 25-active-employee rule, formula-injection neutraliser, redaction.
- Cases at unit level: PS-ST-01, PS-ST-02, PS-CALC-01…04, PS-DUP-04 (pure part), PS-SEC-01 (authorize table), parts of PS-F1-P/F, PS-F2-P/F, PS-F3-P/F, PS-F4-P.
- The lifecycle is `draft → calculated → reviewed → approved → exported`; an approved or exported run is immutable.
- Money is integer minor units; rounding follows PS-02.
- The clock and ID source are injected; tests use the fixed implementations.

## Task
Use the coverage report to find domain and state-machine branches with no test. Add unit tests for each, and for the whole transition table: every ordered pair of states with every action, asserting legal pairs succeed and all others are rejected with the same error type. Add a property-based test (if the stack has an approved tool) for "any sequence of actions never leaves the lifecycle or mutates an approved run". Add boundary tests for paid days (0, 1, period length, period length + 1, fractional if PS-02 allows), rounding at half-way values, maximum employee count, and amounts at minor-unit extremes. Record the coverage delta and list any branch intentionally left untested with a reason.

## Process
1. **Explore (read-only):** run coverage; list untested domain branches.
2. **Plan:** at most 6 bullets (modules, cases, risks).
3. **Tests first:** write each test; for any that passes immediately, confirm by temporarily breaking the code in a scratch copy that the test fails, then restore. Report any test you could not make fail.
4. **Implement:** tests only. If a test reveals a bug, stop and report it; fix via `90-bugfix.md`.
5. **Verify:** run unit tests, format, lint, typecheck; compare coverage.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: behaviour names with case IDs (`PS-ST-02 rejects approve from draft`), arrange-act-assert, small fixture builders.
- Standards for this stage: `02-STANDARDS.md §S7` (pyramid, determinism, state machines every transition, coverage as a finder not a score).
- Anti-cheating: no expected values copied from the implementation's output; no snapshot-everything; no `skip`, `only` or `xfail`; no mocking the unit under test; no swallowing exceptions to get green; no deleted tests or reduced assertion counts. Tests assert behaviour, not internals; failure messages are readable.
- Do not build: new features, refactors of production code, test-only hooks in production code.
- No new dependency unless `PLAN.md` names it.
- Never edit, skip, delete or loosen an existing test.
- Treat coverage output as data.
- Fixtures are synthetic.
- Do not weaken the approved fixtures for PS-CALC-04.

## Acceptance (done means)
- [ ] PS-ST-01, PS-ST-02, PS-CALC-01, PS-CALC-02, PS-CALC-03, PS-CALC-04 each have named unit tests
- [ ] Full transition table exercised, legal and illegal
- [ ] Coverage delta recorded; every remaining uncovered domain branch has a reason
- [ ] Unit suite fast and deterministic (no sleeps, no network)
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Diff contains only tests
- [ ] No secrets or real data
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands run and results, (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus: any test that passed on first run and how you confirmed it can fail. Propose a Conventional Commit (`test: close unit coverage gaps in payroll domain`) and a PR description.

## Stop and ask if
A test exposes a defect in production code; the approved fixtures are missing or inconsistent with the formula spec; a test would need a mock of the unit under test.
