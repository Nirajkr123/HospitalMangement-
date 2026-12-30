# Module 04: Patient Management – FRD v1.0

**Product:** Multi-tenant Hospital Management System (India)  
**Baseline stack:** ASP.NET Core Web API, React + TypeScript, PostgreSQL  
**Architecture baseline:** Modular monolith, tenant database isolation, configuration-driven workflows.

## 1. Purpose
Patient registration and related workflows for hospital operations.

## 2. Submodule and functional scope
Patient registration; UHID; demographics; contact/guardian/emergency contacts; patient search; duplicate detection and controlled merge; documents; consents; alerts; patient timeline; ABHA linking subject to approved integration.

## 3. Functional requirements
- Patient registration.
- Uhid.
- Demographics.
- Contact/guardian/emergency contacts.
- Patient search.
- Duplicate detection and controlled merge.
- Documents.
- Consents.
- Alerts.
- Patient timeline.
- Abha linking subject to approved integration..

## 4. Logical database entities
`patients, patient_identifiers, patient_addresses, patient_contacts, patient_guardians, patient_documents, patient_consents, patient_alerts, patient_merge_requests, patient_external_ids.`

## 5. Key UI screens
Quick/full registration, patient search, patient profile, document vault, consent history, duplicate review/merge, patient timeline.

## 6. Acceptance criteria
UHID unique at database level. Merge preserves linked visits, orders, bills and clinical history. Restrict and audit sensitive document access.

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
