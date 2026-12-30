# Hospital Management System (HMS)

## Module 1 -- SaaS Platform & Tenant Management

### Feature Requirement Document (FRD)

**Version:** 1.0\
**Date:** 26 December 2026\
**Technology:** ASP.NET Core Web API, React, PostgreSQL\
**Status:** Initial Functional Requirements

------------------------------------------------------------------------

## 1. Module Overview

This module provides the foundation for the Hospital Management SaaS
platform. Its primary purpose is to onboard hospitals, provision their
databases, manage subscriptions, control tenant access and monitor
tenant usage.

A hospital is represented as a **Tenant**. A tenant may contain multiple
branches, departments, users and operational units. Tenant data must
remain isolated from all other tenants.

### 1.1 Objectives

1.  Register hospitals on the SaaS platform.
2.  Create a unique tenant identity for each hospital.
3.  Provision a separate PostgreSQL database for each tenant.
4.  Manage subscription plans and tenant subscriptions.
5.  Manage tenant activation, suspension and deactivation.
6.  Enable or disable modules and features per tenant.
7.  Support shared SaaS and dedicated deployment models.
8.  Track tenant usage, storage and resource limits.
9.  Provide platform-level administration.
10. Maintain auditable records of platform operations.

## 2. Module Architecture

``` text
              SaaS PLATFORM ADMIN
                       |
                Platform Portal
                       |
              ASP.NET Core API
                       |
              Tenant Management
                       |
        +--------------+--------------+
        |              |              |
    Hospital A     Hospital B     Hospital C
        |              |              |
    Tenant DB A    Tenant DB B    Tenant DB C
        |              |              |
    Config A       Config B       Config C
```

The Platform Database stores tenant registry, subscription, database
metadata and provisioning status. Patient, clinical and operational
records remain in their respective hospital databases.

## 3. Functional Submodules

  ID      Submodule                         Priority
  ------- --------------------------------- ----------
  TM-01   Platform Dashboard                High
  TM-02   Tenant Registration               Critical
  TM-03   Tenant Onboarding                 Critical
  TM-04   Tenant Management                 Critical
  TM-05   Database Provisioning             Critical
  TM-06   Subscription Plans                High
  TM-07   Subscription Management           High
  TM-08   Feature & Module Management       High
  TM-09   Tenant Usage Management           High
  TM-10   Tenant Lifecycle Management       Critical
  TM-11   Dedicated Deployment Management   High
  TM-12   Platform Audit Logs               Critical
  TM-13   Notifications                     Medium

------------------------------------------------------------------------

## 4. Detailed Functional Requirements

## TM-01: Platform Dashboard

**Objective:** Provide platform administrators with operational
information about the SaaS platform.

### Features

-   Total registered hospitals.
-   Active tenants.
-   Trial tenants.
-   Suspended tenants.
-   Expired subscriptions.
-   Total registered users.
-   Total active users.
-   Total database storage utilization.
-   Subscription revenue summary.
-   Recent tenant registrations.
-   Recent platform activities.
-   Failed database provisioning jobs.
-   Database health status.
-   Subscription expiry alerts.

### Dashboard Filters

-   Date range.
-   Subscription plan.
-   Tenant status.
-   Deployment type.
-   Hospital category.

## TM-02: Tenant Registration

**Objective:** Register a new hospital on the platform.

### Hospital Registration Fields

  Field                 Type             Required
  --------------------- ---------------- ----------
  Hospital Name         Text             Yes
  Hospital Code         Auto-generated   Yes
  Tenant Slug           Text             Yes
  Hospital Type         Dropdown         Yes
  Hospital Email        Email            Yes
  Contact Number        Phone            Yes
  Alternate Number      Phone            No
  Address               Text             Yes
  State                 Dropdown         Yes
  District              Dropdown         Yes
  PIN Code              Text             Yes
  GST Number            Text             No
  Registration Number   Text             No
  Website               URL              No
  Logo                  File             No
  Subscription Plan     Dropdown         Yes
  Deployment Type       Dropdown         Yes

### Business Rules

1.  Each tenant must have a unique Tenant ID.
2.  Tenant slug must be unique.
3.  Hospital code must be unique.
4.  Email format must be validated.
5.  Phone number must be validated.
6.  Duplicate registration must be prevented.
7.  Registration must generate a tenant onboarding request.
8.  Tenant must not access operational modules before activation.

## TM-03: Tenant Onboarding

**Objective:** Provide a registered hospital with an operational
environment.

### Onboarding Workflow

1.  Hospital Registration.
2.  Contact Verification.
3.  Subscription Plan Assignment.
4.  Tenant Record Creation.
5.  Database Provisioning.
6.  Database Migration Execution.
7.  Initial Admin Account Creation.
8.  Hospital Configuration Initialization.
9.  Tenant Activation.
10. Welcome Notification.

### Features

-   Automatic tenant creation.
-   Automated database creation.
-   Database migration execution.
-   Initial master data seeding.
-   Initial administrator creation.
-   Default role and permission creation.
-   Hospital configuration initialization.
-   Tenant domain mapping.
-   Onboarding progress tracking.
-   Provisioning error handling.
-   Retry failed provisioning jobs.

### Business Rules

-   Onboarding must run through background jobs.
-   A tenant must not become active until required provisioning steps
    complete.
-   Provisioning jobs must be idempotent and safely retryable.
-   Failures must be logged with actionable diagnostic information.
-   Partial provisioning must be handled through a defined retry or
    rollback process.
-   Welcome notifications should be sent only after successful
    activation.

## TM-04: Tenant Management

### Tenant Information

-   Tenant ID.
-   Hospital name.
-   Hospital code.
-   Tenant slug.
-   Contact information.
-   Address.
-   Hospital type.
-   Deployment type.
-   Database identifier.
-   Subscription plan.
-   Tenant status.
-   Creation date.
-   Activation date.
-   Expiry date.

### Available Actions

-   View tenant.
-   Edit tenant details.
-   Activate tenant.
-   Suspend tenant.
-   Deactivate tenant.
-   Change subscription plan.
-   Extend subscription.
-   View usage.
-   View database information.
-   View audit history.

### Tenant Status

  Status                Description
  --------------------- ------------------------------
  PENDING               Registration submitted
  PROVISIONING          Infrastructure being created
  TRIAL                 Trial access
  ACTIVE                Fully operational
  SUSPENDED             Temporarily blocked
  EXPIRED               Subscription expired
  DEACTIVATED           Manually deactivated
  PROVISIONING_FAILED   Provisioning unsuccessful

Status transitions must follow defined business rules and be recorded in
tenant history.

## TM-05: Database Provisioning

**Objective:** Automatically create and configure an isolated PostgreSQL
database for every hospital tenant.

### Features

-   Automatic database creation.
-   Database naming convention.
-   Schema initialization.
-   Migration execution.
-   Initial master data seeding.
-   Database connection registration.
-   Database health monitoring.
-   Database version tracking.
-   Database backup scheduling.
-   Database restoration.
-   Database provisioning logs.

### Proposed Database Naming Convention

``` text
hms_tenant_{tenant_code}
```

Example:

``` text
hms_tenant_hosp001
hms_tenant_hosp002
hms_tenant_hosp003
```

### Database Provisioning Status

-   NOT_STARTED
-   IN_PROGRESS
-   DATABASE_CREATED
-   MIGRATION_RUNNING
-   SEEDING
-   COMPLETED
-   FAILED

### Security Requirements

1.  Database credentials must never be returned to frontend
    applications.
2.  Connection strings must be encrypted at rest.
3.  Database credentials must be accessible only to authorized backend
    infrastructure.
4.  Each tenant must be mapped to its own database.
5.  Tenant database resolution must be performed server-side.
6.  Client requests must never be allowed to select arbitrary database
    identifiers or connection strings.
7.  Provisioning and migration activities must be audited.
8.  Database access must follow least-privilege principles.
9.  Secrets should be stored in a secrets manager or protected secret
    store.

## TM-06: Subscription Plan Management

**Objective:** Define commercial plans and their feature limitations.

### Plan Fields

  Field              Description
  ------------------ -----------------------------------
  Plan ID            Unique identifier
  Plan Name          Starter, Professional, Enterprise
  Plan Code          Unique code
  Description        Plan details
  Billing Cycle      Monthly, Quarterly, Yearly
  Base Price         Subscription price
  Maximum Users      User limit
  Maximum Beds       Bed limit
  Maximum Branches   Branch limit
  Storage Limit      Document storage
  Trial Duration     Trial period
  Is Active          Plan availability

### Plan Configuration

Each subscription plan must support configurable limits.

  Feature             Starter   Professional   Enterprise
  ---------------- ---------- -------------- ------------
  Users                    10             50    Unlimited
  Beds                     25            100    Unlimited
  Branches                  1              3    Unlimited
  OPD                     Yes            Yes          Yes
  IPD                     Yes            Yes          Yes
  Pharmacy           Optional            Yes          Yes
  Laboratory         Optional            Yes          Yes
  Advanced MIS             No       Optional          Yes
  Custom Reports           No        Limited          Yes

The values above are illustrative and are not finalized commercial
pricing or plan commitments.

## TM-07: Subscription Management

### Features

-   Assign subscription to tenant.
-   Start subscription.
-   Renew subscription.
-   Upgrade subscription.
-   Downgrade subscription.
-   Extend subscription.
-   Cancel subscription.
-   Apply discounts.
-   Generate subscription invoices.
-   Track payment history.
-   Manage trial periods.
-   Calculate subscription expiry.
-   Send renewal reminders.

### Subscription Status

-   TRIAL
-   ACTIVE
-   PAST_DUE
-   GRACE_PERIOD
-   SUSPENDED
-   CANCELLED
-   EXPIRED

### Business Rules

1.  Every tenant must have an associated subscription or an explicitly
    approved non-commercial deployment.
2.  Subscription start and end dates must be maintained.
3.  Expiry reminders must be configurable.
4.  Plan changes must be recorded in subscription history.
5.  Downgrades must validate existing resource usage.
6.  Expired subscriptions must follow configurable grace-period
    policies.
7.  Billing records must remain available after subscription expiry.
8.  Subscription suspension must not automatically delete hospital data.

## TM-08: Feature & Module Management

**Objective:** Control which modules and features are available to
individual hospitals.

### Features

-   Module activation.
-   Module deactivation.
-   Feature-level access.
-   Plan-based feature availability.
-   Tenant-specific feature overrides.
-   Feature dependency validation.
-   Feature configuration.
-   Module version tracking.

### Example

A hospital may subscribe to:

-   Patient Management.
-   Appointment Management.
-   OPD.
-   IPD.
-   Pharmacy.
-   Billing.

Another hospital may additionally subscribe to:

-   Laboratory.
-   Radiology.
-   OT.
-   Advanced Analytics.

The application navigation, backend authorization and API access must
all respect module entitlements. Hiding a menu item alone is not
sufficient security.

## TM-09: Tenant Usage Management

### Usage Metrics

-   Active users.
-   Total registered users.
-   Number of beds.
-   Number of branches.
-   Database size.
-   Document storage.
-   API requests.
-   Monthly active users.
-   Enabled modules.

### Features

-   Usage tracking.
-   Configurable resource limits.
-   Limit threshold notifications.
-   Usage history.
-   Usage reports.
-   Plan limit validation.
-   Storage utilization monitoring.

## TM-10: Tenant Lifecycle Management

### Features

-   Tenant activation.
-   Tenant suspension.
-   Tenant reactivation.
-   Subscription expiry.
-   Tenant deactivation.
-   Tenant archival.
-   Tenant data export.
-   Tenant deletion workflow.

### Business Rules

-   Suspension must block normal tenant access without deleting data.
-   Re-activation must restore authorized access.
-   Deactivation must require platform administrator authorization.
-   Data export must be permission-controlled and audited.
-   Permanent deletion must require an approved retention and legal
    review process.
-   No tenant database should be deleted automatically on subscription
    expiry.

## TM-11: Dedicated Deployment Management

**Objective:** Support hospitals requiring independent infrastructure.

### Features

-   Dedicated deployment registration.
-   Hosting environment configuration.
-   Dedicated database configuration.
-   Domain mapping.
-   SSL certificate status.
-   Application version tracking.
-   Deployment health monitoring.
-   Backup monitoring.
-   Upgrade management.
-   Support and maintenance tracking.

Shared SaaS and dedicated deployments should use the same application
release and migration framework wherever possible.

## TM-12: Platform Audit Logs

### Events to Audit

-   Tenant registration.
-   Tenant activation.
-   Tenant suspension.
-   Subscription changes.
-   Module activation/deactivation.
-   Database provisioning.
-   Database migration.
-   Administrative actions.
-   Tenant configuration changes.
-   Data export.
-   Tenant deletion approvals.

### Audit Fields

  Field         Description
  ------------- -------------------------------
  Audit ID      Unique identifier
  User ID       Performing user
  Tenant ID     Related tenant, if applicable
  Action        Action performed
  Entity Type   Affected entity
  Entity ID     Affected record
  IP Address    Source IP
  User Agent    Client information
  Timestamp     Action date/time
  Result        Success/failure
  Metadata      Additional context

Audit records must be protected from unauthorized modification and
access.

## TM-13: Platform Notifications

### Notification Events

-   New tenant registration.
-   Tenant activation.
-   Database provisioning completion.
-   Database provisioning failure.
-   Subscription expiry approaching.
-   Subscription expired.
-   Payment received.
-   Payment failure.
-   Resource limit approaching.
-   Tenant suspended.
-   Tenant reactivated.

### Notification Channels

-   Email.
-   SMS.
-   WhatsApp Business integration.
-   Platform notifications.

------------------------------------------------------------------------

## 5. User Roles & Permissions

  Role                   Responsibility
  ---------------------- ------------------------------------
  Super Admin            Complete platform administration
  Platform Admin         Tenant and platform management
  Finance Admin          Plans, invoices and payments
  Support Admin          Customer support and diagnostics
  Infrastructure Admin   Database and deployment operations
  Tenant Admin           Hospital-level administration

Permissions must be granular and configurable. Infrastructure
administrators should not automatically receive access to clinical
patient records.

## 6. Proposed Database Design

The following entities will reside in the centralized Platform Database.

  Entity                       Purpose
  ---------------------------- ------------------------------------------------
  tenants                      Hospital tenant master
  tenant_contacts              Hospital contact information
  tenant_domains               Tenant domain mapping
  tenant_databases             Database metadata and secure secret references
  tenant_deployments           Deployment information
  tenant_status_history        Tenant status changes
  subscription_plans           Subscription master
  subscription_plan_features   Plan feature configuration
  tenant_subscriptions         Tenant subscriptions
  subscription_history         Subscription changes
  subscription_invoices        Subscription billing
  subscription_payments        Payment records
  modules                      Available product modules
  features                     Available product features
  plan_module_features         Plan entitlements
  tenant_module_features       Tenant-specific overrides
  tenant_usage_metrics         Usage information
  tenant_provisioning_jobs     Provisioning job tracking
  tenant_provisioning_logs     Provisioning execution logs
  platform_users               Platform administrators
  platform_roles               Platform roles
  platform_permissions         Platform permissions
  platform_audit_logs          Platform audit records
  platform_notifications       Platform notifications

### Important Design Considerations

-   All tenant references must use stable UUID identifiers.
-   Database connection secrets should be stored in a secrets manager or
    encrypted secret store, not ordinary plaintext columns.
-   Subscription history must be preserved.
-   Module entitlements must support effective dates.
-   Provisioning jobs must be retryable and idempotent.
-   Platform audit logs should be append-only.
-   Database provisioning credentials must use least-privilege access.

## 7. API Requirements

Proposed API groups:

  API Group      Example Endpoint
  -------------- --------------------------------------------------
  Tenant         `POST /api/platform/tenants`
  Tenant         `GET /api/platform/tenants`
  Tenant         `GET /api/platform/tenants/{id}`
  Tenant         `PUT /api/platform/tenants/{id}`
  Tenant         `PATCH /api/platform/tenants/{id}/status`
  Onboarding     `POST /api/platform/tenants/{id}/provision`
  Onboarding     `GET /api/platform/provisioning/{jobId}`
  Database       `GET /api/platform/tenants/{id}/database-health`
  Plans          `POST /api/platform/subscription-plans`
  Plans          `GET /api/platform/subscription-plans`
  Subscription   `POST /api/platform/tenants/{id}/subscriptions`
  Subscription   `GET /api/platform/tenants/{id}/subscriptions`
  Features       `GET /api/platform/tenants/{id}/features`
  Usage          `GET /api/platform/tenants/{id}/usage`
  Audit          `GET /api/platform/audit-logs`

These are proposed endpoint contracts. Request/response DTOs and
detailed authorization rules will be documented in the API Design
Document.

## 8. User Interface Requirements

### Platform Administration Portal -- Main Navigation

1.  Dashboard
2.  Tenants
3.  Onboarding
4.  Subscriptions
5.  Subscription Plans
6.  Modules & Features
7.  Usage & Limits
8.  Deployments
9.  Database Monitoring
10. Notifications
11. Audit Logs
12. Platform Settings
13. User & Role Management

### Important Screens

-   Platform Dashboard.
-   Tenant List.
-   Add New Tenant.
-   Tenant Details.
-   Tenant Onboarding Wizard.
-   Provisioning Status.
-   Subscription Plan List.
-   Subscription Configuration.
-   Tenant Usage Dashboard.
-   Database Health Dashboard.
-   Deployment Management.
-   Audit Log Viewer.

## 9. Non-Functional Requirements

  Requirement       Expected Behaviour
  ----------------- -------------------------------
  Security          Strong tenant isolation
  Scalability       Support growing tenant count
  Reliability       Recoverable provisioning
  Performance       Efficient tenant resolution
  Availability      Monitoring and alerting
  Maintainability   Modular codebase
  Auditability      Track platform activities
  Data Protection   Encrypt sensitive information
  Automation        Automated onboarding
  Extensibility     Future hosting models

## 10. Acceptance Criteria

The module will be considered ready when:

1.  Platform administrators can register hospitals.
2.  Every hospital receives a unique Tenant ID.
3.  Duplicate tenant slugs and codes are prevented.
4.  New tenant databases can be provisioned automatically.
5.  Database migrations execute successfully.
6.  Initial administrator accounts are created securely.
7.  Tenant activation is controlled by provisioning status.
8.  Tenant database resolution works server-side.
9.  Cross-tenant data access is prevented.
10. Subscription plans can be created and assigned.
11. Tenant modules can be enabled and disabled.
12. Usage limits can be configured and monitored.
13. Tenant suspension and reactivation work correctly.
14. Dedicated deployments can be registered.
15. Platform activities are auditable.
16. Failed provisioning jobs can be retried safely.
17. Subscription expiry does not delete hospital data.

## 11. Dependencies

This module depends on:

-   PostgreSQL infrastructure.
-   ASP.NET Core backend foundation.
-   Authentication and identity infrastructure.
-   Database migration framework.
-   Secrets management.
-   Background job processing.
-   Email/SMS notification services.
-   Logging and monitoring infrastructure.

## 12. Development Priority

  -----------------------------------------------------------------------
  Priority                            Features
  ----------------------------------- -----------------------------------
  P0                                  Tenant registry, onboarding,
                                      database provisioning, tenant
                                      isolation

  P0                                  Platform authentication and
                                      authorization

  P1                                  Subscription plans and tenant
                                      subscriptions

  P1                                  Module and feature entitlements

  P1                                  Tenant lifecycle and audit logs

  P2                                  Usage analytics and resource limits

  P2                                  Dedicated deployment management

  P2                                  Advanced notifications and
                                      reporting
  -----------------------------------------------------------------------

## 13. Out of Scope for This Module

The following will be handled in separate module requirements:

-   Hospital departments and clinical master data.
-   Patient registration and medical records.
-   Doctor and employee management.
-   Appointment and OPD workflows.
-   IPD and nursing workflows.
-   Pharmacy and laboratory operations.
-   Patient billing and hospital accounting.

------------------------------------------------------------------------

**FRD Status:** Initial Version 1.0\
**Module:** SaaS Platform & Tenant Management\
**Next Module:** Identity, Authentication & Authorization\
**Technology:** ASP.NET Core Web API, React, PostgreSQL
