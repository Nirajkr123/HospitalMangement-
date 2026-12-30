# Module 08: EMR/EHR – FRD v1.0

**Product:** Multi-tenant Hospital Management System (India)  
**Baseline stack:** ASP.NET Core Web API, React + TypeScript, PostgreSQL  
**Architecture baseline:** Modular monolith, tenant database isolation, configuration-driven workflows.

## 1. Purpose
Longitudinal chart and related workflows for hospital operations.

## 2. Submodule and functional scope
Longitudinal chart; structured/narrative notes; diagnosis/problem list; allergies; medication history/reconciliation; observations; care plans; documents; signed amendments; break-glass access; FHIR readiness.

## 3. Functional requirements
- Longitudinal chart.
- Structured/narrative notes.
- Diagnosis/problem list.
- Allergies.
- Medication history/reconciliation.
- Observations.
- Care plans.
- Documents.
- Signed amendments.
- Break-glass access.
- Fhir readiness..

## 4. Logical database entities
`clinical_encounters, clinical_documents, document_versions, problem_lists, patient_diagnoses, allergies, medication_statements, observations, care_plans, clinical_codes, break_glass_events.`

## 5. Key UI screens
Patient chart, encounter notes, problem list, allergy/medication reconciliation, observation charts, document viewer, amendment history.

## 6. Acceptance criteria
Signed records are immutable; corrections use amendments. Audit access and emergency break-glass. Store units, provenance, author and effective timestamps.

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
