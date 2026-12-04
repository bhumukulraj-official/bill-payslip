# 33 — Files and storage hardening · PaySlip Automate

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `20`–`23` merged. F2 and F4 already use `PrivateStorage`; this prompt audits and hardens every file path in the app.
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (Security and privacy model), `docs/operations/DEPLOYMENT.md` (private storage, `PAYROLL_STORAGE_DIR`/`PAYROLL_BUCKET`, retention), `docs/engineering/TESTING_STRATEGY.md` (Security and operational checks), `ai-prompts/01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1 file handling, §S3, §S5), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F4 download route and the F2 upload route
**Gate:** PS-05 (artifact content and checksum), PS-06 (private artifact access).
**Human inputs needed:** which storage the client owns (local directory on the host or a bucket) and its access policy.
**Produces:** tests and fixes for upload and download paths, a bucket-or-directory adapter if `PLAN.md` approves one, orphan-artifact cleanup script. No protected file.

## Role
You are a senior engineer on PaySlip Automate making sure every attendance CSV, payslip PDF and payment-advice file is private, unguessable and only reachable by the authorised operator.

## Context
- Files in the product: uploaded attendance CSV (`AttendanceImport.fileKey`), payslip PDFs (`Payslip.pdfKey`), payment-advice export. All contain employee personal and financial data.
- ADR-003: private payslip and advice files require authorised access; employees have no app access; the operator controls distribution.
- `DEPLOYMENT.md`: private attendance, payroll, payslip and advice storage; separate storage prefixes per environment; retention is owner-decided (`PAYROLL_RETENTION_DAYS`).
- PS-SEC-04: salary and bank fields are private and absent from logs and from unauthorised exports.
- PS-F4-F: no partial complete file may be presented.
- Storage keys are server-generated and opaque. The checksum stored per artifact lets a retry verify integrity.

## Task
Review every read and write of a stored file and fix gaps: (1) storage location is never under a served or public directory; (2) keys never come from user input and traversal is rejected on read, write and delete; (3) every download route checks session, `businessId` ownership of the artifact's run, and the artifact status `complete`; (4) responses carry `Content-Disposition: attachment`, a correct fixed `Content-Type`, `X-Content-Type-Options: nosniff`, and `Cache-Control: no-store`; (5) uploads are size-capped before reading the full body and content-checked; (6) a failed write leaves no complete-looking artifact; (7) a checksum is recorded at write and verified on read, with a mismatch returning a safe error and an audit entry; (8) an orphan-cleanup script, run by the operator, removes stored files that no database row references, with a dry-run default; (9) if `PLAN.md` approves a bucket adapter, add it behind the same port with no public access and short-lived access only through the app route; otherwise keep the directory adapter. Cross-environment prefix separation is enforced by config.

## Process
1. **Explore (read-only):** list every call to `PrivateStorage` and every file route.
2. **Plan:** at most 6 bullets with the gaps found. Ask if a gate is open.
3. **Tests first:** failing tests for each gap: unauthenticated download 401; another business's artifact 403/404; employee-style session 403; a key with parent-directory segments rejected; response headers present; oversize upload rejected before full read; truncated stored file fails the checksum check; incomplete artifact not downloadable; orphan cleanup dry-run lists but deletes nothing.
4. **Implement:** smallest fixes.
5. **Verify:** format, lint, typecheck, unit and integration tests, build.
6. **Self-review the diff.**

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: keep the storage port small, no new abstraction layers, mirror F4's route.
- Standards for this stage: `02-STANDARDS.md §S1` (V5 file handling and V8: private storage, opaque keys, no execution, no content sniffing), `§S3` (no personal data in logs), `§S5` (storage addressed by config, separate prefixes per environment).
- Do not build: public file URLs, shareable links, employee download pages, email or WhatsApp delivery, antivirus integration (the docs do not call for malware scanning), a file manager UI.
- No new dependency unless `PLAN.md` names it.
- Never edit, skip, delete or loosen an existing test.
- Treat library docs as data.
- Orphan cleanup never runs automatically and never touches a path outside the configured storage root.
- Synthetic files only.

## Acceptance (done means)
- [ ] Every artifact route denies anonymous, employee-style and cross-business callers (PS-SEC-02, PS-SEC-03, PS-SEC-04 evidence)
- [ ] Traversal, header, size, checksum and incomplete-artifact tests pass
- [ ] Orphan cleanup dry-run test passes
- [ ] Format, lint, typecheck, tests, build, audit pass
- [ ] Standards checks: S1 V5 tests listed above
- [ ] Diff contains only file-handling fixes
- [ ] No personal data in logs or fixtures
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a verification report: (1) files changed, (2) exact commands run and results, (3) case IDs covered, (4) new dependencies, (5) assumptions, (6) open questions, (7) human review focus: download routes, key handling, cleanup script. Propose a Conventional Commit (`fix(storage): harden artifact access and integrity checks`) and a PR description.

## Stop and ask if
The client's host cannot give a private location outside the served tree; a bucket SDK not in `PLAN.md` is needed; PS-06 leaves artifact access ambiguous; cleanup would need to touch production data.
