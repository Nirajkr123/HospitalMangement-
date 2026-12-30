# Module 17: MIS & Analytics – FRD v1.0

**Product:** Multi-tenant Hospital Management System (India)  
**Baseline stack:** ASP.NET Core Web API, React + TypeScript, PostgreSQL  
**Architecture baseline:** Modular monolith, tenant database isolation, configuration-driven workflows.

## 1. Purpose
Role dashboards and related workflows for hospital operations.

## 2. Submodule and functional scope
Role dashboards; OPD/IPD metrics; bed occupancy; revenue/collections/payer mix; lab TAT; pharmacy/inventory; workforce analytics; report builder; exports; scheduled delivery; data quality.

## 3. Functional requirements
- Role dashboards.
- Opd/ipd metrics.
- Bed occupancy.
- Revenue/collections/payer mix.
- Lab tat.
- Pharmacy/inventory.
- Workforce analytics.
- Report builder.
- Exports.
- Scheduled delivery.
- Data quality..

## 4. Logical database entities
`report_definitions, dashboard_definitions, metric_catalogue, report_schedules, report_runs, report_access_logs, analytics_refresh_jobs, data_quality_events.`

## 5. Key UI screens
Executive/branch dashboards, clinical operations, finance, inventory, report builder, scheduled reports, data quality monitor.

## 6. Acceptance criteria
Metric definitions must be documented and reconcile to source data. Enforce export permissions. Use asynchronous reporting/analytics replicas for heavy workloads.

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
