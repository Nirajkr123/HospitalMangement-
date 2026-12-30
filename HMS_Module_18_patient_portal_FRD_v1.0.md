# Module 18: Patient Portal – FRD v1.0

**Product:** Multi-tenant Hospital Management System (India)  
**Baseline stack:** ASP.NET Core Web API, React + TypeScript, PostgreSQL  
**Architecture baseline:** Modular monolith, tenant database isolation, configuration-driven workflows.

## 1. Purpose
Patient account and identity verification and related workflows for hospital operations.

## 2. Submodule and functional scope
Patient account and identity verification; appointment booking; visit/prescription history; released reports; bills/payments/receipts; consent/preferences; notifications; dependent/family access.

## 3. Functional requirements
- Patient account and identity verification.
- Appointment booking.
- Visit/prescription history.
- Released reports.
- Bills/payments/receipts.
- Consent/preferences.
- Notifications.
- Dependent/family access..

## 4. Logical database entities
`portal_accounts, portal_patient_links, portal_sessions, portal_preferences, portal_consents, portal_notifications, portal_payment_attempts, dependent_access_grants, portal_access_logs.`

## 5. Key UI screens
Sign-up/login, patient dashboard, appointments, visits, reports, prescriptions, bills/payments, dependents, profile/consent settings.

## 6. Acceptance criteria
Expose only verified linked patient records and released documents. Confirm payments server-to-server, not from browser redirects. Dependent access is auditable/revocable.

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
