# Deployment, integrations and operations — PaySlip Automate

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, database, private payroll storage or production URL exists yet. Runtime: one Next.js full-stack application with server-side payroll calculation, PDF/CSV generation and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database and private attendance/payroll/payslip/payment-advice storage.
- Client payroll owner/professional supplies salary components/statutory formula/verifier (PS-01), rounding/paid-day/attendance/missing-data rules (PS-02), attendance CSV columns/encoding/period/duplicate rows (PS-03), month/duplicate-run guard and correction/version/void behavior (PS-04), payslip PDF/payment-advice templates/fields/checksum (PS-05), employee bank/payment reference fields/private access (PS-06), representative attendance/payroll fixtures and acceptance signatory.
- No bank/UPI payout, statutory filing or Form16 provider account is required. The client pays hosting/storage directly.

## Provider-specific readiness

There is no live outside provider. Before activation, verify attendance CSV validation, deterministic salary calculation, professional review, duplicate-run guard, payslip PDF and payment-advice export with synthetic employees. Confirm payment advice is for manual bank action only and no verified Form16 or automatic salary transfer is claimed. Any future payout/Form16/statutory integration needs a new ADR, integration contract, professional review and scope/price decision.

## Environment separation

Use separate synthetic development, staging and production businesses, databases, payroll periods and storage prefixes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and payroll operator session.
- `EMPLOYEE_LIMIT=25`, `SALARY_COMPONENT_CONFIG`, `STATUTORY_FORMULA_VERSION`, `PAYROLL_PROFESSIONAL_VERIFIER` — approved payroll configuration.
- `PAYROLL_ROUNDING_MODE`, `PAID_DAY_RULE`, `MISSING_ATTENDANCE_POLICY`, `ATTENDANCE_CSV_COLUMNS`, `ATTENDANCE_ENCODING` — calculation/import behavior.
- `PAYROLL_PERIOD_RULE`, `DUPLICATE_RUN_GUARD`, `PAYROLL_CORRECTION_RULE` — run/version/void behavior.
- `PAYSLIP_TEMPLATE_VERSION`, `PAYMENT_ADVICE_TEMPLATE_VERSION`, `PAYROLL_STORAGE_DIR` or `PAYROLL_BUCKET`, `PAYROLL_RETENTION_DAYS` — private artifacts.
- `EMPLOYEE_PAYMENT_FIELD_POLICY`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — sensitive fields, recovery baseline and sanitized logging.

Never commit real employee salary/bank data, attendance, payslips, credentials or session secrets. Use synthetic employees until production retention/access is approved.

## Proposed commands and deployment sequence

1. Pin Node.js, PDF/CSV dependencies and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private payroll storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS. Run F1–F4 smoke and failure cases: invalid attendance CSV/duplicate rows, missing data, duplicate payroll run, calculation mismatch and unauthorized/failed PDF/export.
4. Verify hand-calculated salary components/rounding/paid days for synthetic employees, professional verification, run/version/void behavior, payslip PDF and payment-advice checksum/fields. Confirm no bank/UPI payout, statutory filing or verified Form16 occurs.
5. Deploy production only after client approval. Record version, migration, salary/attendance/template versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client payroll owner/technical contact owns database/payroll-artifact backups and employee/payroll retention. Proposed baseline until PS-06/PS-08 close: daily encrypted PostgreSQL and private-payroll backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Employee/attendance/payroll/payslip/payment-advice retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe attendance import errors, calculation/verification failures, duplicate-run attempts, PDF/export failures, storage growth, database health and backup age. Alert through one client-approved channel without employee salary/bank/attendance payloads or secrets. No external payout/filing provider cost exists; hosting/storage spend remains under the client-approved cap.

## Minimal incident runbook

- **Incorrect payroll/calculation:** stop approval/PDF/export, preserve salary/attendance/run versions, obtain payroll-professional correction and identify affected employees; never silently overwrite an approved run.
- **Employee/payroll exposure:** revoke affected sessions/artifact access, stop public sharing, preserve sanitized evidence and notify the payroll owner under the approved response process.
- **Duplicate/incorrect run:** void under the approved rule, preserve prior run/audit evidence and reconcile payment advice before any manual bank action.
- **Bad deploy/migration:** stop writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
