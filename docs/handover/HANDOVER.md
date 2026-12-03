# Handover — PaySlip Automate

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹30,500 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for employee profiles, attendance import, payroll calculation and payslip/payment advice |
| Live/staging application | Not deployed | HTTPS URL, payroll operator access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Private payroll artifact storage | Not configured | Access policy, retention and operator-scoped payslip/payment-advice evidence |
| Providers and credentials | Not configured | Client-owned hosting/storage billing and rotated secrets; no bank/UPI/Form16 provider |
| Operational transfer | Not performed | Commands, backup owner, monitoring and incident runbook |
| Final client acceptance | Not recorded | Named payroll owner/professional signatory and approval date |

## Product-specific artifacts to verify

- Up to 25 employee payroll profiles with versioned salary components and private bank/payment reference fields.
- Approved monthly attendance CSV with columns/encoding/period/duplicate-row handling and missing-data behavior.
- Client-reviewed basic salary breakdown with hand-checked formula/rounding/paid days and payroll-professional verification.
- Duplicate-run guard and correction/version/void evidence.
- Payslip PDFs and payment-advice export with approved templates/fields/checksum for manual bank action; no automatic transfer or verified Form16.
- Permission evidence: unauthorized users cannot access employee/payroll artifacts or alter approved runs.

## Open integration/compliance gates

- PS-01: salary components, statutory formula and payroll-professional verifier — Client payroll owner + professional — **Open — blocker**.
- PS-02: rounding, paid-day/attendance rules and missing-data behavior — Client payroll owner — **Open — blocker**.
- PS-03: attendance CSV columns, encoding, period and duplicate-row handling — Client payroll owner — **Open — blocker**.
- PS-04: month/duplicate-run guard and correction/version/void behavior — Client payroll owner + Studio lead — **Open — blocker**.
- PS-05: payslip PDF and payment-advice templates, fields and checksum — Client payroll owner — **Open — blocker**.
- PS-06: employee bank/payment reference fields and private artifact access — Client payroll owner — **Open — blocker**.
- PS-07: UPI salary/Form16 re-scoped to manual payment advice/no verified Form16 — Studio lead + Client owner — **Resolved for this pilot, client sign-off required**.
- PS-08: named acceptance signatory and representative attendance/payroll fixtures — Client owner — **Open — blocker**.
- PS-09: tax, revisions, warranty/support and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, redacted `.env.example`, migrations, salary/attendance/payroll/template versions, synthetic fixtures, payslip/payment-advice samples and known limitations. Invite the client to its own hosting/storage rather than emailing passwords. Rotate temporary secrets and remove developer access only after the client verifies attendance, calculation, PDF/export and restore. Confirm employee/attendance/payroll/payslip/payment-advice export, retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, fixture IDs, salary/attendance/payroll/template versions, hand-check results, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed PaySlip Automate manual-payroll-artifact pilot for one business**. Do not call it built, payout-enabled, Form16-verified or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed employee/payroll data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm salary/statutory/attendance/rounding/duplicate-run/PDF/payment-field rules, professional verifier, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
