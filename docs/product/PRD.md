# Product requirements — PaySlip Automate

Status: proposed for client confirmation. Budget envelope: ₹30,500. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business problem
20-person startups do payroll manually. The original business claims are supplied assumptions, not independently validated market statistics.

## Users and intended result
- **Business owner/operator:** Startup (10-100 emp); approves settings, outputs and exceptions.
- **End user/data subject:** the customer, member, applicant, signer or other affected person where the workflow requires one. Exact permissions and consent are confirmed at kickoff; no public signup by default.

## Pilot functional requirements
1. **F1:** Manage up to 25 employee payroll profiles.
2. **F2:** Import approved monthly attendance CSV.
3. **F3:** Compute a client-reviewed basic salary breakdown.
4. **F4:** Generate payslip PDFs and payment advice export for manual bank action.

## Main user journey
The operator configures the approved inputs and provider sandbox → submits one eligible case → reviews the primary result → approves any external action → confirms the result/history. Human fallback remains available if an integration or model fails.

Domain lifecycle proposal: `draft → calculated → reviewed → approved → exported`.

## Acceptance and success evidence
- Demonstrate F1–F4 using client-approved synthetic fixtures and retain sanitized evidence in the handover checklist.
- Validate one normal case, one invalid input, one permission failure and one provider failure before go-live. See TESTING_STRATEGY.md for feature-specific checks.
- No unsupported claims of accuracy, legal/tax compliance, saved costs, revenue uplift or production performance. Agree numeric targets using a real representative pilot dataset before acceptance.
- For asynchronous actions, show queued/failed/retry state rather than an incorrect success message. No silent data loss or duplicate external action on a retried input.

## Dependencies and launch constraints
- No automatic salary transfers in baseline. Payment advice is for manual bank action only.
- Form16 and statutory deductions require payroll-professional verification; no verified Form16 is generated.
- Prevent duplicate payroll runs with a business + period + version guard.
- The request's “UPI salary + Form16” wording is explicitly re-scoped to manual payment advice/no verified Form16, subject to client sign-off.
- The client supplies salary/statutory formula and professional verification, rounding, attendance CSV format, duplicate-run guard and PDF/payment-advice templates (`PILOT_SPEC.md` §3).

## Non-functional baseline
Use HTTPS, server-side secrets, least-privileged operator access, integer minor-unit money, private payslip/advice files, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable primary screens. Baseline workload is one business and the explicit limits above, not an unlimited multi-tenant SaaS. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build
See `PILOT_SPEC.md` §3. PS-01 through PS-06 and PS-08 are unresolved build/acceptance blockers; PS-09 is a commercial gate. PS-07 records the proposed client re-scope from “UPI salary + Form16” to manual payment advice/no verified Form16 at ₹30,500.
