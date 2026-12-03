# Pilot specification — PaySlip Automate

Status: **Proposed for client confirmation**. Price: **₹30,500**. Buyer: Startup (10–100 employees). This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need and payer

Startups run payroll manually each month. The buyer is a startup founder/payroll operator with up to 25 employees. The buyer pays the studio **₹30,500**; tax treatment is unconfirmed. The client pays hosting and other fees directly.

### Current workflow and cost baseline

Today payroll staff reconcile attendance in Excel, calculate the monthly breakdown, prepare payslips and payment lists, and rely on a payroll professional for statutory outputs. Cost sits in repetitive monthly preparation, correction risk and professional/tool fees. Before M1, confirm employees per run, preparation/review minutes, current payroll spend and bank/payment-advice format; no salary-time saving, payout or Form16 claim is made.

### Jobs to be done

1. Manage up to 25 employee payroll profiles.
2. Import an approved monthly attendance CSV.
3. Compute a client-reviewed basic salary breakdown with duplicate-run protection.
4. Generate payslip PDFs and a payment-advice export for manual bank action.

### Client-showable outcome

The client can import one approved attendance file, review and approve a salary breakdown, generate matching payslip PDFs and export payment advice for manual bank action. A duplicate month/employee run is blocked, and no salary is transferred and no Form16 is represented as verified.

### Constraints and assumptions

- One business, one payroll operator, up to 25 employees, one attendance CSV format, one salary formula/version, one production environment. No live payout execution, statutory filings, verified Form16 generation or enterprise HRMS.
- The request's “UPI salary + Form16” wording is explicitly re-scoped to payment advice for manual bank action and no verified Form16, subject to client sign-off (PS-07). Live payout and statutory/Form16 work is a later priced, payroll-professional-reviewed phase.
- The client supplies salary/statutory formula and professional verification, rounding, attendance CSV format, month/duplicate-run guard and PDF/payment-advice templates.
- Success means F1–F4 pass, calculations and PDFs match the approved fixture, duplicate runs are blocked and the client signs off the evidence.

## 2. FRD-level behavior

### Roles and permissions

- **Payroll operator:** the only human role. Manages employees, imports attendance, reviews/approves calculations, generates payslips/payment advice and exports records.
- **Worker/service:** parses approved CSV, computes the approved formula and renders PDFs/exports; cannot approve payroll, change salary inputs or execute payouts.
- **Employee:** no app access in the pilot; receives only the payslip artifact the operator chooses to share.
- **Anonymous/public:** no access to employee, salary, attendance or payroll data.

### F1 — Manage up to 25 employee payroll profiles

- **Actor:** Payroll operator.
- **Input:** employee ID/name, pay components, bank/payment reference fields approved for advice, tax/statutory fields and active status.
- **Output:** saved employee profile with a versioned salary structure.
- **Validation:** required fields/lengths, employee ID uniqueness, at most 25 active employees, money in minor units and approved salary components.
- **Empty state:** no employees shows a create/import action and blocks payroll calculation.
- **Error state:** invalid profile or duplicate employee ID preserves safe values and shows field errors.
- **Permission failure:** worker/employee/anonymous cannot read/edit profiles; cross-business access is denied.

### F2 — Import approved monthly attendance CSV

- **Actor:** Payroll operator uploads; worker parses.
- **Input:** month/period and CSV with approved employee ID, attendance/paid-day fields and encoding.
- **Output:** `AttendanceImport` with row-level validation results and an import version.
- **Validation:** file type/size/row limits, exact columns, period match, known active employee IDs, numeric ranges and duplicate row detection.
- **Empty state:** no import shows the required template and no calculation action.
- **Error state:** malformed/unknown/duplicate rows are rejected with a row-level report; no partial payroll run is calculated until the approved correction path.
- **Permission failure:** worker cannot approve an import; anonymous/cross-business upload/read is denied.

### F3 — Compute client-reviewed basic salary breakdown

- **Actor:** worker computes; operator reviews/approves.
- **Input:** approved attendance import, employee salary versions, approved formula/statutory config and rounding rules.
- **Output:** `PayrollRun` in `calculated`, then `reviewed`/`approved`, with per-employee earnings/deductions/net and formula version.
- **Validation:** one run per business + period + approved version; calculations use minor units and approved rounding; missing attendance/salary data blocks the affected employee.
- **Empty state:** no valid attendance/employees means no calculation and a clear blocker.
- **Error state:** formula/config error leaves the run unapproved with a visible error; recalculation creates a new version and does not silently overwrite an approved run.
- **Permission failure:** worker cannot approve; employee/anonymous cannot read calculations; cross-business access is denied.

### F4 — Generate payslip PDFs and payment advice

- **Actor:** Operator approves; worker renders/exports.
- **Input:** approved payroll run, approved payslip PDF template and payment-advice format.
- **Output:** per-employee payslip PDFs and one payment-advice export with run ID, employee count, net total and checksum; manual bank action remains external.
- **Validation:** PDFs match the approved run and template; advice rows/totals match; export is idempotent by run ID; no bank/UPI payout is executed.
- **Empty state:** no approved run means no PDFs/advice.
- **Error state:** render/export failure leaves the run approved but the artifact `failed` and retryable; no partial file is presented as complete.
- **Permission failure:** worker cannot approve/export without operator approval; employee/anonymous cannot access other employees' artifacts; cross-business access is denied.

### State and action rules

`draft → calculated → reviewed → approved → exported`

- Valid attendance/salary inputs and calculation: `draft → calculated`; invalid/missing data leaves `draft` with row-level errors.
- Operator review: `calculated → reviewed`; approval: `reviewed → approved` with actor/timestamp/formula version.
- Successful PDF/advice export: `approved → exported`; failed export leaves `approved` and a retryable artifact.
- Any salary/attendance/formula change after calculation creates a new run version and returns it to `draft`; an approved/exported run is immutable.
- A second run for the same business + period + version is blocked; a correction uses the approved versioning/void path.

## 3. Open decisions

| ID | Decision | Owner | Status | Build/acceptance impact |
|---|---|---|---|---|
| PS-01 | Salary components, statutory formula and payroll-professional verifier | Client payroll owner + professional | **Open — blocker** | Blocks F3 and M1 |
| PS-02 | Rounding, paid-day/attendance rules and missing-data behavior | Client payroll owner | **Open — blocker** | Blocks F2/F3 |
| PS-03 | Attendance CSV columns, encoding, period and duplicate-row handling | Client payroll owner | **Open — blocker** | Blocks F2 |
| PS-04 | Month/duplicate-run guard and correction/version/void behavior | Client payroll owner + Studio lead | **Open — blocker** | Blocks F3/F4 |
| PS-05 | Payslip PDF and payment-advice templates, fields and checksum | Client payroll owner | **Open — blocker** | Blocks F4 |
| PS-06 | Employee bank/payment reference fields and private artifact access | Client payroll owner | **Open — blocker** | Blocks F1/F4 privacy acceptance |
| PS-07 | Request wording re-scoped from “UPI salary + Form16” to manual payment advice/no verified Form16 at ₹30,500 | Studio lead + Client owner | **Resolved for this pilot, client sign-off required** | Written in PRD/SCOPE/request; payout/Form16 later |
| PS-08 | Named acceptance signatory and representative attendance/payroll fixtures | Client owner | **Open — blocker** | Blocks M2/M3 |
| PS-09 | Tax treatment, revisions, warranty/support and IP terms | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved formula, CSV, duplicate-run, template, privacy and acceptance-owner items must be closed before a development prompt is treated as build-ready.
