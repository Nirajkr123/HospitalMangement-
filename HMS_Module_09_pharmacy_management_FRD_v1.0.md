# Module 09: Pharmacy Management – FRD v1.0

**Product:** Multi-tenant Hospital Management System (India)  
**Baseline stack:** ASP.NET Core Web API, React + TypeScript, PostgreSQL  
**Architecture baseline:** Modular monolith, tenant database isolation, configuration-driven workflows.

## 1. Purpose
Drug/formulary master and related workflows for hospital operations.

## 2. Submodule and functional scope
Drug/formulary master; prescription queue; dispensing; substitution controls; batch/expiry stock; FEFO; purchase/GRN integration; partial dispense; returns; wastage; recalls; pharmacy billing.

## 3. Functional requirements
- Drug/formulary master.
- Prescription queue.
- Dispensing.
- Substitution controls.
- Batch/expiry stock.
- Fefo.
- Purchase/grn integration.
- Partial dispense.
- Returns.
- Wastage.
- Recalls.
- Pharmacy billing..

## 4. Logical database entities
`drug_products, formulations, formularies, prescriptions, prescription_items, dispense_headers, dispense_items, inventory_batches, stock_ledger, pharmacy_returns, stock_adjustments.`

## 5. Key UI screens
Drug master, formulary, prescription queue, dispensing counter, batch stock, returns, expiry dashboard, pharmacy reports.

## 6. Acceptance criteria
Trace every dispense to batch and stock ledger. Block expired/blocked batches. Stock movements are immutable ledger entries; corrections use reversals/adjustments.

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
