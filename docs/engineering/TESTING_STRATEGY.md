# Testing and acceptance — PaySlip Automate

Status: **cases defined; execution not yet recorded**. Use approved synthetic employees, attendance and salary fixtures. Every case needs fixture, environment, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| PS-F1-P / PS-F1-F | Employee profiles | **Pass:** up to 25 valid unique employee profiles save with versioned salary components and approved bank-reference fields. | **Fail:** duplicate employee ID, invalid component, employee 26 or failed save is rejected with field errors; worker/employee/anonymous/cross-business access is denied. |
| PS-F2-P / PS-F2-F | Attendance CSV import | **Pass:** the approved columns/period/known employees parse with an import version and row-level success report. | **Fail:** malformed CSV, wrong period, unknown/duplicate employee or out-of-range days produces a row-level rejection and no payroll calculation; cross-business upload is denied. |
| PS-F3-P / PS-F3-F | Reviewed salary breakdown | **Pass:** the approved formula/rounding produces the expected per-employee earnings/deductions/net and the operator reviews/approves with actor/time/version. | **Fail:** missing attendance/salary or formula error leaves the run unapproved; worker cannot approve; duplicate period/version is blocked; post-approval input change creates a new version. |
| PS-F4-P / PS-F4-F | Payslip PDFs/payment advice | **Pass:** PDFs match the approved run and one advice export has matching rows, employee count, net total and checksum. | **Fail:** render/export failure leaves a retryable artifact and no partial complete file; retry is idempotent; worker cannot export without approval; employee/anonymous/other-business access is denied; no payout occurs. |

## State, calculation and duplicate-run checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including invalid import, review/approval, failed export and post-approval versioning.
- Test minor-unit rounding, paid-day boundaries, zero/negative components if allowed, statutory formula fixtures and a 100x minor-unit integrity check through PDF/advice.
- Attempt a second run for the same business + period + version and confirm it is blocked; a correction uses the approved version/void path.
- Retry the same export ID and confirm one logical PDF/advice set and checksum; approved/exported runs remain immutable.

## Security and operational checks

- Worker cannot approve/change salary inputs; employee/anonymous cannot access payroll data; cross-business access is denied.
- Bank/payment reference fields and salary data are private, type/length checked and absent from logs/unauthorized exports.
- Staging smoke, backup restore and one representative employee/attendance/calculation/PDF/advice verification are recorded before M3. No bank/UPI call is made.

## Release gate / evidence register

No unresolved critical/high security, payroll-calculation or data-loss defect is accepted. The payroll owner approves F1–F4, formula/rounding/duplicate-run/template policy and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, result, timestamp and reviewer |
| Calculation evidence | Formula/input versions, attendance fixture, per-employee breakdown and rounding result |
| Artifact evidence | Run ID, PDF/advice checksum, row count/net total and export retry result |
| Handover | Accepted limitations, retention owner and client signatory |
