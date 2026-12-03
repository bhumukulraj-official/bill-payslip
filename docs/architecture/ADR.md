# Architecture Decision Records — PaySlip Automate

These records cover the ₹30,500 bounded pilot for one payroll operator, up to 25 employees and manual bank action.

## ADR-001 — Next.js full-stack application with no payout integration

- **Status:** Accepted
- **Context:** The request mentioned UPI salary and Form16, but the approved pilot computes reviewed payslips and payment advice for manual bank action. Live payouts and statutory documents require professional and provider controls.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and a maintained PDF/CSV path. Do not add bank/UPI payout execution, statutory filing or verified Form16 generation. Keep the operator as the approver and the bank action manual.
- **Consequences:** The pilot has no payment-provider contract and no salary transfer. The client must sign off the re-scope (PS-07). Payout/Form16 requires a new ADR, payroll-professional review and scope/price decision.

## ADR-002 — PostgreSQL with versioned inputs and immutable approved runs

- **Status:** Accepted
- **Context:** Payroll must be reproducible and duplicate monthly runs must be prevented. Salary, attendance and formula changes after approval must not silently alter payslips.
- **Decision:** Use PostgreSQL for `Employee`, `SalaryVersion`, `AttendanceImport`, `AttendanceRow`, `PayrollRun`, `Payslip`, `PaymentAdvice`, `ExportBatch` and `AuditEntry`. Store money as integer minor units with approved rounding. Enforce a unique business + period + approved run version and immutable approved/exported runs; corrections create a new version.
- **Consequences:** Calculations and artifacts can be reproduced and audited. The client must approve formula, duplicate-run and correction rules. Exact constraints/indexes/retention are set after PS-01 to PS-06 close.

## ADR-003 — Single payroll-operator authorization

- **Status:** Accepted
- **Context:** Employee salary and bank-reference data is sensitive, and the pilot has one operator. Employees do not need app access to receive a payslip artifact.
- **Decision:** Use one maintained operator authentication mechanism with secure sessions and business-scoped authorization. Worker may parse/calculate/render but cannot approve payroll or change salary inputs. Employees and anonymous users have no app access; the operator controls artifact distribution. Private payslip/advice files require authorized access.
- **Consequences:** No employee portal or multi-role RBAC is built. The client must own operator offboarding and artifact handling. Employee self-service or multi-client payroll needs a new ADR and price.

## ADR-004 — Deterministic calculation and idempotent artifact export

- **Status:** Accepted
- **Context:** The same attendance/salary/formula inputs must produce the same breakdown, and retrying PDF/advice generation must not create conflicting artifacts.
- **Decision:** Compute payroll synchronously for up to 25 employees using a versioned deterministic formula and approved rounding. Persist per-employee results before review. Generate PDFs and payment advice only from an approved run, with an export ID/checksum and idempotent retry. Record formula/input versions on every artifact; no bank/UPI call is made.
- **Consequences:** Results are testable without a provider and artifacts reconcile to the run. The client must approve formula/templates and retention. Larger payrolls, background imports or payout automation require new scope and professional review.
