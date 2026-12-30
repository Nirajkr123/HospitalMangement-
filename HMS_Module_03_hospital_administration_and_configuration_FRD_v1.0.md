# Module 03: Hospital Administration & Configuration – FRD v1.0

**Product:** Multi-tenant Hospital Management System (India)  
**Baseline stack:** ASP.NET Core Web API, React + TypeScript, PostgreSQL  
**Architecture baseline:** Modular monolith, tenant database isolation, configuration-driven workflows.

## 1. Purpose
Hospital profile and related workflows for hospital operations.

## 2. Submodule and functional scope
Hospital profile; branches; departments; specialties; units; doctors/staff directory; wards/rooms/beds; service locations; shifts/holidays; schedules; numbering series; configurable masters; approval of sensitive settings.

## 3. Functional requirements
- Hospital profile.
- Branches.
- Departments.
- Specialties.
- Units.
- Doctors/staff directory.
- Wards/rooms/beds.
- Service locations.
- Shifts/holidays.
- Schedules.
- Numbering series.
- Configurable masters.
- Approval of sensitive settings..

## 4. Logical database entities
`hospital_profile, branches, departments, units, specialties, staff_profiles, doctor_profiles, wards, rooms, beds, work_schedules, holidays, numbering_series, hospital_settings, master_values.`

## 5. Key UI screens
Setup wizard, branch setup, department/specialty setup, doctor directory, bed setup, schedules, numbering configuration, master-data screens.

## 6. Acceptance criteria
Number series must be concurrency-safe. Deactivated masters remain visible in historical records but cannot be selected for new transactions. Branch permissions apply server-side.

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
