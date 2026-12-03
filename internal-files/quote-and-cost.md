# Cost — PaySlip Automate

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹30,500
- Total in paise for payment APIs: 3050000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹6,100 | 610000 |
| Implement the approved pilot workflow | ₹16,775 | 1677500 |
| Acceptance tests and defect corrections | ₹4,575 | 457500 |
| Deployment instructions and handover | ₹3,050 | 305000 |
| **Total** | **₹30,500** | **3050000** |

## Payment schedule
- Advance, on accepted quote: ₹15,250 (1525000 paise)
- Final, on the agreed review gate: ₹15,250 (1525000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Live payout execution, statutory filings, verified Form16 generation, enterprise HRMS. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| PS-01 salary components/statutory formula/professional verifier | Client payroll owner + professional | Open — blocker | M1; blocks payroll |
| PS-02 rounding/paid-day/attendance/missing-data rules | Client payroll owner | Open — blocker | M1; blocks attendance/payroll |
| PS-03 attendance CSV columns/encoding/period/duplicate rows | Client payroll owner | Open — blocker | M1; blocks attendance |
| PS-04 duplicate-run guard/correction/version/void | Client payroll owner + Studio lead | Open — blocker | M1; blocks payroll/export |
| PS-05 payslip PDF/payment-advice templates/fields/checksum | Client payroll owner | Open — blocker | M2; blocks artifacts |
| PS-06 employee bank/payment fields and private access | Client payroll owner | Open — blocker | M1/M2; blocks privacy acceptance |
| PS-08 acceptance signatory and attendance/payroll fixtures | Client owner | Open — blocker | M2/M3; blocks acceptance |
| PS-07 request wording re-scoped from “UPI salary + Form16” to manual payment advice/no verified Form16 at ₹30,500 | Studio lead + Client owner | Resolved for this pilot, client sign-off required | Written in PRD/SCOPE/request; payout/Form16 later |
| PS-09 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
