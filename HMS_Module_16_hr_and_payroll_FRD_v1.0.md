# Module 16: HR & Payroll – FRD v1.0

**Product:** Multi-tenant Hospital Management System (India)  
**Baseline stack:** ASP.NET Core Web API, React + TypeScript, PostgreSQL  
**Architecture baseline:** Modular monolith, tenant database isolation, configuration-driven workflows.

## 1. Purpose
Employee/staff master and related workflows for hospital operations.

## 2. Submodule and functional scope
Employee/staff master; organization structure; designations/contracts; duty rosters; attendance imports; leave; salary heads/formulas; payroll approval; payslips; bank export; professional credentials and expiry alerts.

## 3. Functional requirements
- Employee/staff master.
- Organization structure.
- Designations/contracts.
- Duty rosters.
- Attendance imports.
- Leave.
- Salary heads/formulas.
- Payroll approval.
- Payslips.
- Bank export.
- Professional credentials and expiry alerts..

## 4. Logical database entities
`employees, employment_records, designations, employee_departments, shift_rosters, attendance_records, leave_types, leave_applications, salary_heads, salary_structures, payroll_runs, payroll_entries, payslips, professional_credentials.`

## 5. Key UI screens
Employee directory/profile, roster planner, attendance, leave inbox, salary configuration, payroll run, payslip, credential tracker.

## 6. Acceptance criteria
Payroll is reproducible from approved inputs and formula versions. Restrict salary data. Attendance imports are traceable and duplicate-safe.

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
