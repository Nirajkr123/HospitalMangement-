# Module 15: Finance & Accounting – FRD v1.0

**Product:** Multi-tenant Hospital Management System (India)  
**Baseline stack:** ASP.NET Core Web API, React + TypeScript, PostgreSQL  
**Architecture baseline:** Modular monolith, tenant database isolation, configuration-driven workflows.

## 1. Purpose
Chart of accounts and related workflows for hospital operations.

## 2. Submodule and functional scope
Chart of accounts; financial periods; journals; AP/AR; vendor invoices/payments; bank/cash book; reconciliation; cost centres/budgets; fixed assets/depreciation; tax ledgers; financial statements.

## 3. Functional requirements
- Chart of accounts.
- Financial periods.
- Journals.
- Ap/ar.
- Vendor invoices/payments.
- Bank/cash book.
- Reconciliation.
- Cost centres/budgets.
- Fixed assets/depreciation.
- Tax ledgers.
- Financial statements..

## 4. Logical database entities
`chart_of_accounts, financial_years, accounting_periods, cost_centres, journal_vouchers, journal_lines, posting_rules, ar_invoices, ap_invoices, vendor_payments, bank_accounts, bank_reconciliations, budgets, fixed_assets.`

## 5. Key UI screens
Finance dashboard, chart of accounts, journal voucher, posting exceptions, AP/AR ageing, payment run, bank reconciliation, budget vs actual, financial statements.

## 6. Acceptance criteria
Posted journals must balance. Never delete posted entries; reverse them. Reconcile subledgers to control accounts. Lock closed periods; validate statutory rules professionally.

## Cross-cutting requirements
- **Tenant isolation:** Bind each request to a server-resolved tenant. Never accept database names or connection strings from the browser.
- **Authorization:** Enforce tenant, branch, department, role and resource permissions in APIs; UI hiding is not security.
- **Audit:** Capture actor, tenant, timestamp, action, entity, source context and appropriate before/after values. Never log passwords, tokens or unnecessary clinical payloads.
- **Concurrency:** Use database constraints and transactions for UHIDs, bookings, bed allocations, stock movements and financial posting.
- **Data lifecycle:** Preserve required clinical/financial history. Use amendments, versioning or reversals rather than destructive edits.
- **Reliability:** Background jobs and integrations must be retryable, idempotent and observable.
- **Privacy/security:** Encrypt traffic and sensitive data at rest; protect secrets; apply least privilege, retention and backup policies.
- **Operations:** Use UTC in storage, tenant-local rendering, pagination, structured logs, correlation IDs, health checks and automated tenant-isolation tests.

## Delivery priorities
P0 = required for initial safe release; P1 = core operational capability; P2 = advanced workflows/integrations; P3 = optional enhancements.
Logical entities and screens are design candidates, not a finalized physical schema. Confirm field-level rules, indexes, retention, legal requirements and vendor integration contracts during detailed design. ABDM/ABHA, FHIR, HL7 and DICOM integrations require separate conformance and partner testing.


## 7. Sign-off checklist
- [ ] Product owner approves scope and priorities.
- [ ] Hospital stakeholders validate workflows.
- [ ] Security/privacy review completed.
- [ ] Database and API design reviewed.
- [ ] Acceptance criteria converted into test cases.
- [ ] Dependencies and external integrations confirmed.
