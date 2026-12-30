# Module 12: OT & Surgery Management – FRD v1.0

**Product:** Multi-tenant Hospital Management System (India)  
**Baseline stack:** ASP.NET Core Web API, React + TypeScript, PostgreSQL  
**Architecture baseline:** Modular monolith, tenant database isolation, configuration-driven workflows.

## 1. Purpose
Surgery request/catalogue and related workflows for hospital operations.

## 2. Submodule and functional scope
Surgery request/catalogue; pre-op assessment and consent; OT scheduling; team assignment; safety checklist; anaesthesia; intra-op notes; implants/consumables; recovery/PACU; post-op handover.

## 3. Functional requirements
- Surgery request/catalogue.
- Pre-op assessment and consent.
- Ot scheduling.
- Team assignment.
- Safety checklist.
- Anaesthesia.
- Intra-op notes.
- Implants/consumables.
- Recovery/pacu.
- Post-op handover..

## 4. Logical database entities
`surgery_requests, surgery_catalogue, ot_theatres, ot_bookings, surgical_team_assignments, preop_assessments, surgical_consents, safety_checklists, anaesthesia_records, operative_notes, implant_usage, recovery_records.`

## 5. Key UI screens
Surgery request, OT calendar, pre-op checklist, theatre dashboard, intra-op record, implant/consumable capture, PACU handover, operative report.

## 6. Acceptance criteria
Prevent unauthorized resource conflicts. Enforce consent/checklist policy. Trace implants and consumables to batch/serial and preserve signed operative records.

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
