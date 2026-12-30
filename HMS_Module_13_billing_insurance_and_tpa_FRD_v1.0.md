# Module 13: Billing, Insurance & TPA – FRD v1.0

**Product:** Multi-tenant Hospital Management System (India)  
**Baseline stack:** ASP.NET Core Web API, React + TypeScript, PostgreSQL  
**Architecture baseline:** Modular monolith, tenant database isolation, configuration-driven workflows.

## 1. Purpose
Charge master/rate cards and related workflows for hospital operations.

## 2. Submodule and functional scope
Charge master/rate cards; estimates/packages; OPD/IPD charges; invoices/receipts; advances; discounts; refunds; payer split; insurance eligibility/preauth; claims; remittance; denial; cashier close.

## 3. Functional requirements
- Charge master/rate cards.
- Estimates/packages.
- Opd/ipd charges.
- Invoices/receipts.
- Advances.
- Discounts.
- Refunds.
- Payer split.
- Insurance eligibility/preauth.
- Claims.
- Remittance.
- Denial.
- Cashier close..

## 4. Logical database entities
`charge_items, rate_cards, payer_contracts, packages, estimates, bill_headers, bill_lines, payments, allocations, refunds, credit_notes, insurance_payers, preauth_requests, claims, claim_lines, remittances, cashier_shifts.`

## 5. Key UI screens
Charge master, estimate, OPD/IPD bill, cashier, patient ledger, payer setup, preauth queue, claim workbench, remittance reconciliation, day-end close.

## 6. Acceptance criteria
Bill lines trace to source service and rate version. Totals and payer splits reconcile. Discount/refund overrides require permission and reason. Validate tax rules with qualified advisors.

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
