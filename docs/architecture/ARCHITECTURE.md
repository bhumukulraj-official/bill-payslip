# Architecture — PaySlip Automate

Status: proposed minimal design for the ₹30,500 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Explicit decisions are in `ADR.md`.

## Deployment shape and modules

**One Next.js full-stack application with server-side payroll calculation and PDF/CSV generation.** Modules: operator identity/employee profiles/salary versions → attendance CSV import/validation → deterministic payroll calculation → review/approval → payslip PDF/payment-advice export → audit/error handling. Every mutation passes server-side validation and business-scope authorization. No bank/UPI payout, statutory filing or Form16 generator exists.

Data flow: approved employee/salary versions + validated attendance → calculated run → operator review/approval → immutable approved run → PDFs/advice with checksum. Calculation and export are synchronous for up to 25 employees and idempotent by run/export ID. A failed export leaves the approved run intact and the artifact retryable.

## Conceptual data model and access

- `Employee(id,businessId,employeeCode,name,bankReference,status)` — Operator read/write; Worker read. Unique business + employee code; max 25 active.
- `SalaryVersion(id,employeeId,version,components,approvedBy,approvedAt)` — Operator read/write/approve; Worker read.
- `AttendanceImport(id,businessId,period,fileKey,status,rowReport,version)` — Operator read/create; Worker create/parse.
- `AttendanceRow(id,importId,employeeId,paidDays,rawValues,status)` — Operator read; Worker create. Unique import + employee.
- `PayrollRun(id,businessId,period,version,formulaVersion,status,reviewedBy,approvedBy,approvedAt)` — Operator read/review/approve; Worker create/calculate. Unique business + period + version.
- `Payslip(id,runId,employeeId,earningsMinor,deductionsMinor,netMinor,pdfKey,checksum)` — Operator read/export; Worker create/render.
- `PaymentAdvice(id,runId,exportId,rowCount,netTotalMinor,checksum,status)` — Operator read/export; Worker create/render. Export ID is idempotent.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Operator read; service append. Redact salary/bank fields.

All entities carry stable IDs, business scope and created/updated timestamps. Money is integer minor units with approved rounding. Foreign keys prevent cross-business/employee/run relationships. Approved/exported runs are immutable. Exact constraints/indexes/retention are implemented after PS-01 to PS-06 close.

## State flow and invariants

`draft → calculated → reviewed → approved → exported`

- Valid attendance/salary inputs and calculation: `draft → calculated`; invalid/missing data leaves `draft` with row-level errors.
- Operator review: `calculated → reviewed`; approval: `reviewed → approved` with actor/timestamp/formula version.
- Successful PDF/advice export: `approved → exported`; failed export leaves `approved` and a retryable artifact.
- Any salary/attendance/formula change after calculation creates a new run version and returns it to `draft`; an approved/exported run is immutable.
- A second run for the same business + period + version is blocked; a correction uses the approved versioning/void path.

Reject actions that do not apply to the current state and use version/transaction guards on calculation/approval/export mutations. A failed export preserves retryable state and visible evidence. No preview or import approves payroll.

## Security and privacy model

- Single-business scope. Every employee, salary, attendance, run, payslip and advice query checks business ownership; no public or employee routes.
- Use one maintained operator auth mechanism with secure sessions. Worker may parse/calculate/render but cannot approve or change salary inputs. Employees/anonymous have no app access.
- Validate CSV type/size/columns/period, employee IDs, paid-day ranges, salary components and minor-unit money; parameterize database access.
- Store payslip/advice files privately with authorized access. Record audit entries for import, calculation, review/approval, export and denied attempts; redact salary/bank fields from logs.
- Use synthetic employees/attendance until production approval. Agree retention/backup and professional formula verification before real payroll.

## Product-specific safety / design decisions

- No automatic salary transfer, statutory filing or verified Form16 is provided; payment advice is for manual bank action.
- Formula/statutory deductions require payroll-professional verification; no compliance claim is made.
- Duplicate period/version runs are blocked; approved/exported runs are immutable and corrections are versioned.

These decisions are recorded with Status, Context, Decision and Consequences in `ADR.md`.
