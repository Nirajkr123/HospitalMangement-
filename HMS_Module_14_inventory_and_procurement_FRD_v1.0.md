# Module 14: Inventory & Procurement – FRD v1.0

**Product:** Multi-tenant Hospital Management System (India)  
**Baseline stack:** ASP.NET Core Web API, React + TypeScript, PostgreSQL  
**Architecture baseline:** Modular monolith, tenant database isolation, configuration-driven workflows.

## 1. Purpose
Item/store masters and related workflows for hospital operations.

## 2. Submodule and functional scope
Item/store masters; requisitions/indents; approvals; RFQ/comparison; purchase orders; GRN/inspection; supplier returns; inter-store transfers; stock issue; batch/serial/expiry; stock count/reconciliation.

## 3. Functional requirements
- Item/store masters.
- Requisitions/indents.
- Approvals.
- Rfq/comparison.
- Purchase orders.
- Grn/inspection.
- Supplier returns.
- Inter-store transfers.
- Stock issue.
- Batch/serial/expiry.
- Stock count/reconciliation..

## 4. Logical database entities
`items, item_categories, units_of_measure, stores, stock_locations, suppliers, purchase_requisitions, requisition_lines, purchase_orders, po_lines, goods_receipts, stock_ledger, stock_transfers, stock_counts, stock_adjustments.`

## 5. Key UI screens
Item master, store dashboard, indent, approval inbox, RFQ comparison, PO, GRN, stock ledger, transfer, stock count, expiry dashboard.

## 6. Acceptance criteria
Stock balances reconcile to ledger. Track batch/serial from receipt to issue. Enforce approval matrix. Block negative stock unless explicitly authorized by policy.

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
