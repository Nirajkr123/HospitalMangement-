# Module 07: IPD Management – FRD v1.0

**Product:** Multi-tenant Hospital Management System (India)  
**Baseline stack:** ASP.NET Core Web API, React + TypeScript, PostgreSQL  
**Architecture baseline:** Modular monolith, tenant database isolation, configuration-driven workflows.

## 1. Purpose
Admission request and related workflows for hospital operations.

## 2. Submodule and functional scope
Admission request; bed reservation/allocation; transfers; ward census; nursing station; care plan; daily rounds; discharge planning; discharge; transfer-out/absconded/deceased workflows.

## 3. Functional requirements
- Admission request.
- Bed reservation/allocation.
- Transfers.
- Ward census.
- Nursing station.
- Care plan.
- Daily rounds.
- Discharge planning.
- Discharge.
- Transfer-out/absconded/deceased workflows..

## 4. Logical database entities
`admission_requests, admissions, bed_reservations, bed_assignments, bed_status_history, patient_transfers, ward_census, discharge_plans, discharge_records, nursing_assignments.`

## 5. Key UI screens
Admission desk, bed board, admission details, transfer workflow, ward census, nursing station, discharge planner/checklist.

## 6. Acceptance criteria
Prevent overlapping active bed assignments. Preserve bed history and chargeable duration. Discharge overrides require authorization and reason.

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
