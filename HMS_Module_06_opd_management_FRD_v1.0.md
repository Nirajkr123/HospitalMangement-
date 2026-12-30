# Module 06: OPD Management – FRD v1.0

**Product:** Multi-tenant Hospital Management System (India)  
**Baseline stack:** ASP.NET Core Web API, React + TypeScript, PostgreSQL  
**Architecture baseline:** Modular monolith, tenant database isolation, configuration-driven workflows.

## 1. Purpose
Opd encounter and related workflows for hospital operations.

## 2. Submodule and functional scope
OPD encounter; queue/token; triage/vitals; consultation notes; complaint/history/examination; diagnosis; lab/radiology/procedure/pharmacy orders; referral; follow-up; visit closure.

## 3. Functional requirements
- Opd encounter.
- Queue/token.
- Triage/vitals.
- Consultation notes.
- Complaint/history/examination.
- Diagnosis.
- Lab/radiology/procedure/pharmacy orders.
- Referral.
- Follow-up.
- Visit closure..

## 4. Logical database entities
`opd_encounters, encounter_status_history, triage_records, vital_observations, clinical_notes, diagnoses, service_orders, referrals, follow_up_plans, encounter_signatures.`

## 5. Key UI screens
OPD dashboard, token queue, triage, consultation workspace, diagnosis search, order composer, referral/follow-up, visit summary.

## 6. Acceptance criteria
Signed notes cannot be silently overwritten. Orders link patient, encounter and ordering clinician. Clinical documentation must not be blocked by billing outage.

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
