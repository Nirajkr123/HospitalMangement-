# HMS – Remaining Module-wise Feature Requirements v1.0

Consolidated FRD for Modules 02–19. Module 01 is maintained in its separately delivered document.

---

# Module 02: Identity, Authentication & Authorization

## Purpose and scope
User directory; tenant memberships; invitations; login/logout; password reset; MFA; rotating refresh tokens; session/device management; RBAC; branch/department/resource scopes; delegated access; security events and login history.

## Logical database entities
`platform_users, tenant_users, memberships, roles, permissions, role_permissions, user_roles, sessions, refresh_tokens, mfa_methods, login_attempts, security_events, invitations, delegated_access.`

## Key UI screens
Login/MFA, user directory, invitation, user profile, role matrix, permission scopes, active sessions, security history.

## Acceptance criteria
Tenant must be resolved server-side; no client-supplied database selection. Enforce deny-by-default API authorization. Revoke refresh-token families on reuse. Test cross-tenant access, token revocation and permission changes.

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


---

# Module 03: Hospital Administration & Configuration

## Purpose and scope
Hospital profile; branches; departments; specialties; units; doctors/staff directory; wards/rooms/beds; service locations; shifts/holidays; schedules; numbering series; configurable masters; approval of sensitive settings.

## Logical database entities
`hospital_profile, branches, departments, units, specialties, staff_profiles, doctor_profiles, wards, rooms, beds, work_schedules, holidays, numbering_series, hospital_settings, master_values.`

## Key UI screens
Setup wizard, branch setup, department/specialty setup, doctor directory, bed setup, schedules, numbering configuration, master-data screens.

## Acceptance criteria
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


---

# Module 04: Patient Management

## Purpose and scope
Patient registration; UHID; demographics; contact/guardian/emergency contacts; patient search; duplicate detection and controlled merge; documents; consents; alerts; patient timeline; ABHA linking subject to approved integration.

## Logical database entities
`patients, patient_identifiers, patient_addresses, patient_contacts, patient_guardians, patient_documents, patient_consents, patient_alerts, patient_merge_requests, patient_external_ids.`

## Key UI screens
Quick/full registration, patient search, patient profile, document vault, consent history, duplicate review/merge, patient timeline.

## Acceptance criteria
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


---

# Module 05: Appointment Management

## Purpose and scope
Doctor schedules and slots; booking; walk-ins; reschedule/cancel; no-show; waitlist; reminders; token generation; capacity and overbooking rules.

## Logical database entities
`doctor_schedules, schedule_slots, appointments, appointment_status_history, appointment_reschedules, appointment_waitlists, queue_tokens, notification_jobs.`

## Key UI screens
Appointment calendar, slot search, booking wizard, walk-in, doctor day sheet, queue board, waitlist.

## Acceptance criteria
Prevent double-booking with transactional constraints. Status changes are historized. Reminders are retryable with delivery status.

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


---

# Module 06: OPD Management

## Purpose and scope
OPD encounter; queue/token; triage/vitals; consultation notes; complaint/history/examination; diagnosis; lab/radiology/procedure/pharmacy orders; referral; follow-up; visit closure.

## Logical database entities
`opd_encounters, encounter_status_history, triage_records, vital_observations, clinical_notes, diagnoses, service_orders, referrals, follow_up_plans, encounter_signatures.`

## Key UI screens
OPD dashboard, token queue, triage, consultation workspace, diagnosis search, order composer, referral/follow-up, visit summary.

## Acceptance criteria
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


---

# Module 07: IPD Management

## Purpose and scope
Admission request; bed reservation/allocation; transfers; ward census; nursing station; care plan; daily rounds; discharge planning; discharge; transfer-out/absconded/deceased workflows.

## Logical database entities
`admission_requests, admissions, bed_reservations, bed_assignments, bed_status_history, patient_transfers, ward_census, discharge_plans, discharge_records, nursing_assignments.`

## Key UI screens
Admission desk, bed board, admission details, transfer workflow, ward census, nursing station, discharge planner/checklist.

## Acceptance criteria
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


---

# Module 08: EMR/EHR

## Purpose and scope
Longitudinal chart; structured/narrative notes; diagnosis/problem list; allergies; medication history/reconciliation; observations; care plans; documents; signed amendments; break-glass access; FHIR readiness.

## Logical database entities
`clinical_encounters, clinical_documents, document_versions, problem_lists, patient_diagnoses, allergies, medication_statements, observations, care_plans, clinical_codes, break_glass_events.`

## Key UI screens
Patient chart, encounter notes, problem list, allergy/medication reconciliation, observation charts, document viewer, amendment history.

## Acceptance criteria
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


---

# Module 09: Pharmacy Management

## Purpose and scope
Drug/formulary master; prescription queue; dispensing; substitution controls; batch/expiry stock; FEFO; purchase/GRN integration; partial dispense; returns; wastage; recalls; pharmacy billing.

## Logical database entities
`drug_products, formulations, formularies, prescriptions, prescription_items, dispense_headers, dispense_items, inventory_batches, stock_ledger, pharmacy_returns, stock_adjustments.`

## Key UI screens
Drug master, formulary, prescription queue, dispensing counter, batch stock, returns, expiry dashboard, pharmacy reports.

## Acceptance criteria
Trace every dispense to batch and stock ledger. Block expired/blocked batches. Stock movements are immutable ledger entries; corrections use reversals/adjustments.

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


---

# Module 10: Laboratory Information System (LIS)

## Purpose and scope
Test catalogue/panels; reference ranges; lab orders; accessioning; barcode/specimen collection; worklists; analyzer integration; result entry; validation; critical-result alerts; report release; QC.

## Logical database entities
`lab_tests, lab_panels, reference_ranges, lab_orders, lab_order_items, specimens, specimen_events, lab_worklists, lab_results, result_versions, verifications, lab_qc_records, lab_instruments.`

## Key UI screens
Test catalogue, order worklist, collection desk, barcode labels, sample reception, result entry, verification queue, report viewer, QC dashboard.

## Acceptance criteria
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


---

# Module 11: Radiology Information System (RIS/PACS)

## Purpose and scope
Imaging catalogue; scheduling; modality worklists; screening; accessioning; DICOM integration; PACS storage/viewer; radiology reporting; verification/addenda; dose/contrast records.

## Logical database entities
`imaging_procedures, modalities, imaging_orders, imaging_appointments, imaging_accessions, imaging_studies, dicom_metadata, radiology_reports, report_versions, radiology_worklists, dose_records.`

## Key UI screens
Imaging catalogue, modality schedule, screening, modality worklist, viewer launch, radiologist worklist, report editor, verified report viewer.

## Acceptance criteria
Store image objects in PACS/object storage, not PostgreSQL. Link study identifiers to patient/order. Secure and audit image/report access.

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


---

# Module 12: OT & Surgery Management

## Purpose and scope
Surgery request/catalogue; pre-op assessment and consent; OT scheduling; team assignment; safety checklist; anaesthesia; intra-op notes; implants/consumables; recovery/PACU; post-op handover.

## Logical database entities
`surgery_requests, surgery_catalogue, ot_theatres, ot_bookings, surgical_team_assignments, preop_assessments, surgical_consents, safety_checklists, anaesthesia_records, operative_notes, implant_usage, recovery_records.`

## Key UI screens
Surgery request, OT calendar, pre-op checklist, theatre dashboard, intra-op record, implant/consumable capture, PACU handover, operative report.

## Acceptance criteria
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


---

# Module 13: Billing, Insurance & TPA

## Purpose and scope
Charge master/rate cards; estimates/packages; OPD/IPD charges; invoices/receipts; advances; discounts; refunds; payer split; insurance eligibility/preauth; claims; remittance; denial; cashier close.

## Logical database entities
`charge_items, rate_cards, payer_contracts, packages, estimates, bill_headers, bill_lines, payments, allocations, refunds, credit_notes, insurance_payers, preauth_requests, claims, claim_lines, remittances, cashier_shifts.`

## Key UI screens
Charge master, estimate, OPD/IPD bill, cashier, patient ledger, payer setup, preauth queue, claim workbench, remittance reconciliation, day-end close.

## Acceptance criteria
Bill lines trace to source service and rate version. Totals and payer splits reconcile. Discount/refund overrides require permission and reason. Validate tax rules with qualified advisors.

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


---

# Module 14: Inventory & Procurement

## Purpose and scope
Item/store masters; requisitions/indents; approvals; RFQ/comparison; purchase orders; GRN/inspection; supplier returns; inter-store transfers; stock issue; batch/serial/expiry; stock count/reconciliation.

## Logical database entities
`items, item_categories, units_of_measure, stores, stock_locations, suppliers, purchase_requisitions, requisition_lines, purchase_orders, po_lines, goods_receipts, stock_ledger, stock_transfers, stock_counts, stock_adjustments.`

## Key UI screens
Item master, store dashboard, indent, approval inbox, RFQ comparison, PO, GRN, stock ledger, transfer, stock count, expiry dashboard.

## Acceptance criteria
Stock balances reconcile to ledger. Track batch/serial from receipt to issue. Enforce approval matrix. Block negative stock unless explicitly authorized by policy.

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


---

# Module 15: Finance & Accounting

## Purpose and scope
Chart of accounts; financial periods; journals; AP/AR; vendor invoices/payments; bank/cash book; reconciliation; cost centres/budgets; fixed assets/depreciation; tax ledgers; financial statements.

## Logical database entities
`chart_of_accounts, financial_years, accounting_periods, cost_centres, journal_vouchers, journal_lines, posting_rules, ar_invoices, ap_invoices, vendor_payments, bank_accounts, bank_reconciliations, budgets, fixed_assets.`

## Key UI screens
Finance dashboard, chart of accounts, journal voucher, posting exceptions, AP/AR ageing, payment run, bank reconciliation, budget vs actual, financial statements.

## Acceptance criteria
Posted journals must balance. Never delete posted entries; reverse them. Reconcile subledgers to control accounts. Lock closed periods; validate statutory rules professionally.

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


---

# Module 16: HR & Payroll

## Purpose and scope
Employee/staff master; organization structure; designations/contracts; duty rosters; attendance imports; leave; salary heads/formulas; payroll approval; payslips; bank export; professional credentials and expiry alerts.

## Logical database entities
`employees, employment_records, designations, employee_departments, shift_rosters, attendance_records, leave_types, leave_applications, salary_heads, salary_structures, payroll_runs, payroll_entries, payslips, professional_credentials.`

## Key UI screens
Employee directory/profile, roster planner, attendance, leave inbox, salary configuration, payroll run, payslip, credential tracker.

## Acceptance criteria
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


---

# Module 17: MIS & Analytics

## Purpose and scope
Role dashboards; OPD/IPD metrics; bed occupancy; revenue/collections/payer mix; lab TAT; pharmacy/inventory; workforce analytics; report builder; exports; scheduled delivery; data quality.

## Logical database entities
`report_definitions, dashboard_definitions, metric_catalogue, report_schedules, report_runs, report_access_logs, analytics_refresh_jobs, data_quality_events.`

## Key UI screens
Executive/branch dashboards, clinical operations, finance, inventory, report builder, scheduled reports, data quality monitor.

## Acceptance criteria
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


---

# Module 18: Patient Portal

## Purpose and scope
Patient account and identity verification; appointment booking; visit/prescription history; released reports; bills/payments/receipts; consent/preferences; notifications; dependent/family access.

## Logical database entities
`portal_accounts, portal_patient_links, portal_sessions, portal_preferences, portal_consents, portal_notifications, portal_payment_attempts, dependent_access_grants, portal_access_logs.`

## Key UI screens
Sign-up/login, patient dashboard, appointments, visits, reports, prescriptions, bills/payments, dependents, profile/consent settings.

## Acceptance criteria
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


---

# Module 19: Doctor Portal

## Purpose and scope
Doctor login/profile; schedule; appointments/queue; patient chart; consultation notes; diagnosis/prescriptions; orders/results; referrals/follow-up; IPD rounds; tasks and notifications.

## Logical database entities
`doctor_portal_preferences, doctor_schedule_views, doctor_patient_assignments, clinical_task_lists, result_acknowledgements, doctor_notifications, doctor_device_sessions.`

## Key UI screens
Doctor dashboard, schedule, OPD queue, patient chart, consultation workspace, orders/results, IPD rounds, tasks/notifications.

## Acceptance criteria
Restrict access to assigned/permitted patients, with audited emergency access. Attribute every clinical action to clinician identity. Critical results remain visible until acknowledged/escalated.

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

