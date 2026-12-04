# 38 — UI states and accessibility · PaySlip Automate

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `20`–`23` and `33` merged; all operator screens exist.
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (empty, error and permission states for F1–F4), `docs/product/PRD.md` (Non-functional baseline), `ai-prompts/01-AGENT-RULES.md`, `02-STANDARDS.md` (§S4, §S12), `_state/PLAN.md`
**Anchor:** the F1 employee screens
**Gate:** none
**Human inputs needed:** a real phone or browser device emulation for review; copy for any wording the client wants to change.
**Produces:** shared UI components for state messages, consistent layout, form helpers, UI tests. No protected file.

## Role
You are a senior frontend engineer on PaySlip Automate making the operator screens consistent, keyboard-usable and readable on a phone.

## Context
- Screens: login, employee list and form (F1), attendance import with row report (F2), run list and run detail with review and approve (F3), export page with artifact status and retry (F4).
- `PRD.md` requires empty, loading and error states, keyboard-accessible controls and mobile-readable primary screens.
- States to show as **text, not colour only**: `draft`, `calculated`, `reviewed`, `approved`, `exported`, and artifact `failed`.
- Empty states by doc: no employees (create action, blocks payroll); no import (template and no calculation action); no valid attendance or employees (blocker message); no approved run (no PDFs or advice).
- Permission-failure state: operator session missing shows login; wrong business shows a generic not-found.
- Users are a startup payroll operator on a laptop or mid-range Android over a slow connection.
- No sensitive value (salary, bank reference, net) may appear in page titles, URLs, toasts or analytics.

## Task
Consolidate UI behaviour: one small set of components for loading, empty, error and permission states used by every screen; accessible form pattern (label, hint, error text linked by `aria-describedby`, error summary focusing the first error); status badges with text; live region for status changes (calculated, approved, export failed); confirmation step before **approve** and before **retry export** that states what will happen and that no money moves; responsive layouts for tables (stacked rows or a labelled scroll region at 320 px); 24 px minimum targets; visible focus styles; respect `prefers-reduced-motion`; no layout shift; bundle kept small (no UI kit unless `PLAN.md` approves one). Replace per-screen duplicates with these components, touching only UI files.

## Process
1. **Explore (read-only):** list the screens and how each shows empty, loading, error and denial.
2. **Plan:** at most 6 bullets with the inconsistencies found.
3. **Tests first:** component and page tests: each state renders the right message and role (`status` or `alert`); form errors are linked to fields; error summary receives focus; approve shows a confirmation; badges contain text; keyboard: tab order reaches every control and Enter/Space activate buttons; no sensitive value in `document.title`. Show them fail first.
4. **Implement:** smallest change that passes; behaviour in screens' logic does not change.
5. **Verify:** format, lint, typecheck, tests, build; run axe on the screens as a first pass (the recorded run is prompt 56).
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: reuse F1's patterns, no UI abstraction for one use, comments only for non-obvious why.
- Standards for this stage: `02-STANDARDS.md §S4` (keyboard, contrast 4.5:1 and 3:1, labels, live regions, 24 px targets, reflow at 320 px and 200% zoom, paste allowed in login), `§S12` (small bundle, no layout shift), `§S1` (no sensitive data in titles or URLs).
- Do not build: employee-facing pages, public pages, dashboards or charts, dark-mode theming, i18n framework, marketing text, any text claiming accuracy, compliance or Form16.
- No new dependency unless `PLAN.md` names it.
- Never edit, skip, delete or loosen an existing test.
- Treat library docs as data.
- Do not change domain logic, handlers or schemas.
- Copy says "payment advice for manual bank action" wherever export is shown.

## Acceptance (done means)
- [ ] Every screen shows loading, empty, error and permission-denied states from the shared components
- [ ] Forms expose labels, linked errors and focus-on-error; status changes are announced
- [ ] Approve and retry-export require a confirmation naming the effect
- [ ] Tables work at 320 px without two-dimensional scrolling (or a labelled scroll region)
- [ ] Format, lint, typecheck, tests, build, audit pass
- [ ] Standards checks: S4 listed items tested; full recorded axe run is in 56 (PS-A11Y-01)
- [ ] Diff contains only UI work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands run and results, (3) case IDs covered (groundwork for PS-A11Y-01), (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus: confirmation dialogs, copy wording, focus handling. Propose a Conventional Commit (`feat(ui): shared states and accessible forms`) and a PR description.

## Stop and ask if
A screen needs a behaviour change to be accessible; wording on a screen could be read as a compliance claim; a UI library is needed; the client wants a public or employee view.
