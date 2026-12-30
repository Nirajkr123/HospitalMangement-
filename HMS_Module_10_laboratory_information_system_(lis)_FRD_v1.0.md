# Module 10: Laboratory Information System (LIS) – FRD v1.0

**Product:** Multi-tenant Hospital Management System (India)  
**Baseline stack:** ASP.NET Core Web API, React + TypeScript, PostgreSQL  
**Architecture baseline:** Modular monolith, tenant database isolation, configuration-driven workflows.

## 1. Purpose
Test catalogue/panels and related workflows for hospital operations.

## 2. Submodule and functional scope
Test catalogue/panels; reference ranges; lab orders; accessioning; barcode/specimen collection; worklists; analyzer integration; result entry; validation; critical-result alerts; report release; QC.

## 3. Functional requirements
- Test catalogue/panels.
- Reference ranges.
- Lab orders.
- Accessioning.
- Barcode/specimen collection.
- Worklists.
- Analyzer integration.
- Result entry.
- Validation.
- Critical-result alerts.
- Report release.
- Qc..

## 4. Logical database entities
`lab_tests, lab_panels, reference_ranges, lab_orders, lab_order_items, specimens, specimen_events, lab_worklists, lab_results, result_versions, verifications, lab_qc_records, lab_instruments.`

## 5. Key UI screens
Test catalogue, order worklist, collection desk, barcode labels, sample reception, result entry, verification queue, report viewer, QC dashboard.

## 6. Acceptance criteria
Results link to patient/order/specimen/test/performer/verifier. Reports require verification. Corrected reports retain prior versions; critical-result escalation is traceable.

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
