# Hospital Management System (HMS)

## High-Level Product Architecture & Project Planning Document

**Version:** 1.0\
**Date:** 26 December 2026\
**Product Type:** Multi-Tenant SaaS + Customizable Hospital Management
Platform\
**Technology:** ASP.NET Core Web API + React + PostgreSQL\
**Document Status:** Initial Product Planning

------------------------------------------------------------------------

## 1. Project Overview

### 1.1 Introduction

The objective is to develop a comprehensive, scalable and customizable
Hospital Management System (HMS) that can serve different types of
healthcare organizations, ranging from small clinics and nursing homes
to large multi-specialty hospitals and hospital chains.

The application will be developed as a SaaS-based platform with support
for dedicated customer deployments.

The system will provide centralized management of hospital operations,
clinical workflows, patient records, billing, pharmacy, laboratory,
inventory, finance, human resources and administration.

### 1.2 Product Vision

To build a unified healthcare management platform that simplifies
hospital operations, improves patient care coordination, automates
administrative processes and provides actionable business insights.

### 1.3 Product Objectives

1.  Develop a complete hospital management platform.
2.  Support multiple hospitals through a centralized SaaS platform.
3.  Maintain separate databases for individual hospitals.
4.  Provide configurable workflows for different hospital requirements.
5.  Support small, medium and large hospitals.
6.  Provide customizable billing, prescriptions, reports and documents.
7.  Integrate with Indian healthcare ecosystems.
8.  Support multi-branch and hospital-chain operations.
9.  Provide secure patient information management.
10. Create a commercially viable subscription-based software product.

## 2. Target Market

  Segment         Target Customers
  --------------- ------------------------------------------
  Small           Clinics, nursing homes, small hospitals
  Medium          50--200 bed hospitals
  Large           200+ bed multi-specialty hospitals
  Enterprise      Hospital chains and healthcare groups
  Institutional   Government and institutional hospitals
  Specialized     Diagnostic centres and specialty clinics

## 3. Product Scope

  -----------------------------------------------------------------------
  No.                     Module                  Description
  ----------------------- ----------------------- -----------------------
  1                       Patient Management      Patient registration
                                                  and medical profiles

  2                       Appointment Management  Doctor schedules and
                                                  appointment booking

  3                       OPD Management          Outpatient consultation
                                                  management

  4                       IPD Management          Admission, ward and bed
                                                  management

  5                       EMR/EHR                 Electronic medical
                                                  records

  6                       Pharmacy                Medicine and pharmacy
                                                  operations

  7                       Laboratory (LIS)        Laboratory and
                                                  diagnostic workflows

  8                       Radiology (RIS/PACS)    Medical imaging
                                                  management

  9                       OT Management           Operation theatre and
                                                  surgery management

  10                      Billing & Insurance     Patient billing and
                                                  insurance

  11                      Inventory & Procurement Stock and purchasing

  12                      Finance & Accounting    Financial operations

  13                      HR & Payroll            Hospital employee
                                                  management

  14                      Administration          Hospital configuration
                                                  and administration

  15                      MIS & Analytics         Operational and
                                                  financial reports

  16                      Patient Portal          Patient self-service

  17                      Doctor Portal           Doctor-specific
                                                  workspace

  18                      SaaS Management         Tenant and subscription
                                                  management
  -----------------------------------------------------------------------

Detailed functional requirements for each module will be prepared
separately.

## 4. Proposed Technology Stack

### 4.1 Backend

  Technology              Purpose
  ----------------------- -------------------------
  ASP.NET Core Web API    Backend application
  C#                      Programming language
  PostgreSQL              Relational database
  Dapper                  Data access
  Entity Framework Core   Selective ORM usage
  Redis                   Caching
  SignalR                 Real-time communication
  Hangfire                Background processing
  Serilog                 Application logging
  FluentValidation        Input validation
  JWT                     Authentication

### 4.2 Frontend

  Technology        Purpose
  ----------------- -------------------------
  React             Frontend framework
  TypeScript        Programming language
  Vite              Build tooling
  Material UI       UI component library
  React Router      Navigation
  TanStack Query    API data management
  Zustand           State management
  React Hook Form   Form management
  Zod               Schema validation
  Recharts          Dashboard and analytics

### 4.3 Infrastructure

-   Cloud hosting infrastructure.
-   PostgreSQL database hosting.
-   Redis cache.
-   Object storage for documents and reports.
-   Automated database backups.
-   Centralized logging and monitoring.
-   CI/CD deployment pipeline.
-   SSL/TLS.
-   Domain and tenant management.

## 5. Application Architecture

### 5.1 Architectural Approach

The initial application will follow a **Modular Monolith Architecture**.

Each business module will have its own logical boundaries,
responsibilities and application services.

This approach will help maintain a manageable codebase while keeping the
system ready for future microservices extraction.

### 5.2 Proposed Backend Structure

``` text
HospitalOS.API
HospitalOS.Application
HospitalOS.Domain
HospitalOS.Infrastructure
HospitalOS.Shared
HospitalOS.Identity
HospitalOS.TenantManagement
HospitalOS.Modules
    ├── Patient
    ├── Appointment
    ├── OPD
    ├── IPD
    ├── EMR
    ├── Pharmacy
    ├── Laboratory
    ├── Radiology
    ├── OT
    ├── Billing
    ├── Inventory
    ├── Finance
    ├── HR
    ├── Reporting
    └── Administration
```

### 5.3 Frontend Structure

The React application will follow a feature-based modular structure.

``` text
src/
├── core/
│   ├── auth/
│   ├── tenant/
│   ├── permissions/
│   └── layout/
├── modules/
│   ├── patient/
│   ├── appointment/
│   ├── opd/
│   ├── ipd/
│   ├── emr/
│   ├── pharmacy/
│   ├── laboratory/
│   ├── billing/
│   └── inventory/
├── shared/
│   ├── components/
│   ├── hooks/
│   └── utilities/
└── app/
```

## 6. SaaS Multi-Tenant Architecture

### 6.1 Tenant Management

Each hospital registered on the platform will be treated as an
independent tenant.

The platform will maintain a centralized tenant registry containing:

-   Tenant ID
-   Hospital name
-   Hospital code
-   Database identifier
-   Deployment type
-   Subscription plan
-   Tenant status
-   Activation date
-   Expiry date
-   Configuration reference

### 6.2 Database Strategy

The proposed architecture will use **Database-per-Tenant**.

  -----------------------------------------------------------------------
  Database                            Responsibility
  ----------------------------------- -----------------------------------
  Platform Database                   Tenant registry, subscription and
                                      platform configuration

  Hospital Database                   Hospital operational and clinical
                                      data

  Dedicated Database                  Optional dedicated customer
                                      deployment
  -----------------------------------------------------------------------

Every hospital will have an independent database.

The application will resolve the tenant context after authentication and
authorization. Database connections will be obtained through a secure
tenant database resolver. Client requests must never be allowed to
select arbitrary database connections.

### 6.3 Deployment Models

#### Model A: Shared SaaS

-   Shared application infrastructure.
-   Multiple hospital tenants.
-   Separate database for every hospital.
-   Centralized application updates.
-   Subscription-based access.

#### Model B: Dedicated Deployment

-   Dedicated application environment.
-   Dedicated database.
-   Hospital-specific domain.
-   Customer-specific integrations.
-   Custom deployment and maintenance.

Both deployment models will use the same core product codebase.

## 7. Customization Architecture

Customization will be one of the major product capabilities.

The application should allow each hospital to configure its own
operational requirements without modifying the core application code.

### 7.1 Configuration Capabilities

-   Hospital profile and branding.
-   Departments and designations.
-   User roles and permissions.
-   Dynamic patient fields.
-   Clinical forms and templates.
-   Billing rules.
-   Service charges.
-   Number series.
-   Document templates.
-   Approval workflows.
-   Notification settings.
-   Reports and dashboard widgets.
-   Module activation and deactivation.

### 7.2 Customization Levels

**Level 1: Configuration**\
Changes through hospital administration settings.

**Level 2: Workflow Customization**\
Custom approval rules, dynamic forms and business workflows.

**Level 3: Custom Extensions**\
Hospital-specific integrations, additional business logic and
specialized modules.

All customizations must be version-controlled and compatible with future
product updates.

## 8. Security Architecture

Security will be treated as a core system requirement.

The application will implement:

1.  Role-Based Access Control (RBAC).
2.  Tenant-level isolation.
3.  Department and resource-level permissions.
4.  Secure authentication.
5.  Multi-factor authentication.
6.  Encrypted communication.
7.  Encryption of sensitive data.
8.  Patient record access logging.
9.  Complete audit trails.
10. Secure document storage.
11. Session and device management.
12. Backup and disaster recovery.
13. Rate limiting and API protection.
14. Secure secrets management.

Clinical information must only be accessible to authorized users based
on their responsibilities and permissions.

## 9. Indian Healthcare Integrations

  Integration         Purpose
  ------------------- ------------------------------
  ABDM                Digital healthcare ecosystem
  ABHA                Health identity
  FHIR R4             Healthcare interoperability
  HL7                 Healthcare data exchange
  DICOM               Radiology and imaging
  TPA                 Insurance processing
  Payment Gateway     Online payments
  SMS Gateway         Patient notifications
  WhatsApp Business   Patient communication
  Email               Communication and reports

Integration availability will depend on the relevant provider APIs,
access approvals and applicable policies.

## 10. Database Architecture

The PostgreSQL database will be organized into logical schemas.

  Schema        Responsibility
  ------------- ------------------------------------
  platform      Tenant and subscription management
  identity      Users, roles and permissions
  master        Hospital master data
  patient       Patient information
  appointment   Appointment management
  opd           OPD operations
  ipd           IPD operations
  clinical      Clinical records and prescriptions
  pharmacy      Pharmacy operations
  laboratory    Laboratory operations
  radiology     Imaging operations
  ot            Operation theatre
  billing       Billing and payments
  finance       Accounting
  inventory     Procurement and stock
  hr            Employees and payroll
  audit         Audit and activity records

Detailed entity relationships, table definitions, constraints and
indexes will be documented in the Database Design Document.

## 11. Development Roadmap

### Phase 0 -- Product Foundation

-   Solution architecture.
-   Project structure.
-   Database foundation.
-   Authentication and authorization.
-   Tenant management.
-   Hospital onboarding.
-   Tenant database provisioning.
-   Configuration engine.
-   Audit infrastructure.
-   Common frontend framework.
-   CI/CD foundation.

### Phase 1 -- Core Hospital Management

-   Hospital setup.
-   Department management.
-   Doctor management.
-   Patient registration.
-   UHID generation.
-   Appointment management.
-   OPD management.
-   Basic billing.

### Phase 2 -- Clinical Management

-   EMR/EHR.
-   Diagnosis.
-   Prescription.
-   IPD management.
-   Bed and ward management.
-   Nursing management.
-   Discharge management.

### Phase 3 -- Hospital Operations

-   Pharmacy.
-   Laboratory.
-   Radiology.
-   OT management.
-   Inventory.
-   Procurement.

### Phase 4 -- Finance & Administration

-   Advanced billing.
-   Insurance and TPA.
-   Accounting.
-   HR and payroll.
-   Doctor commission.
-   Advanced MIS.

### Phase 5 -- Advanced Healthcare Platform

-   ABDM integration.
-   Patient portal.
-   Doctor portal.
-   Mobile applications.
-   FHIR integration.
-   DICOM integration.
-   Advanced analytics.
-   AI-assisted features.

### Phase 6 -- Commercial SaaS Platform

-   Subscription management.
-   Pricing plans.
-   Automated tenant onboarding.
-   Dedicated hosting.
-   Customer support portal.
-   Usage monitoring.
-   Automated upgrades.
-   Disaster recovery.

## 12. SaaS Business Model

The platform will follow a subscription-based commercial model.

  Plan             Target
  ---------------- ----------------------------
  Starter          Clinics and nursing homes
  Professional     Small and medium hospitals
  Business         Mid-size hospitals
  Enterprise       Large hospitals
  Hospital Chain   Multi-branch organizations

Additional revenue opportunities:

-   Implementation charges.
-   Customization charges.
-   Dedicated hosting.
-   Additional module subscriptions.
-   Third-party integrations.
-   Premium support.
-   Data migration services.

Pricing and commercial packaging will be finalized after feature scope
and infrastructure cost analysis.

## 13. Non-Functional Requirements

  Category           Requirement
  ------------------ ------------------------------------------
  Scalability        Support increasing hospitals and users
  Performance        Optimized APIs and database queries
  Availability       Reliable application infrastructure
  Security           Strong authentication and access control
  Isolation          Tenant-level data separation
  Reliability        Automated backups and recovery
  Maintainability    Modular and reusable architecture
  Extensibility      Configuration-driven design
  Localization       English and Hindi initially
  Auditability       Traceable user activities
  Interoperability   Standard healthcare integrations
  Usability          Responsive and role-based interfaces

## 14. Development Standards

The development team will follow these principles:

-   Clean and modular code organization.
-   Consistent naming conventions.
-   Reusable frontend components.
-   Centralized error handling.
-   API versioning.
-   Request validation.
-   Database migration management.
-   Automated unit and integration testing.
-   Secure coding practices.
-   Code reviews.
-   Technical documentation.
-   Environment-based configuration.
-   Centralized logging and monitoring.

## 15. Project Documentation Deliverables

  -----------------------------------------------------------------------
  Document                            Purpose
  ----------------------------------- -----------------------------------
  Product Architecture Document       Overall product architecture

  Software Requirements Specification Complete system requirements
  (SRS)                               

  Module-wise Feature Requirement     Detailed functional requirements
  Documents                           

  Database Design Document            Tables and relationships

  API Design Document                 API endpoints and contracts

  UI/UX Specification                 Screens and user workflows

  Security Design Document            Security architecture

  Deployment Architecture             SaaS and dedicated deployment

  Testing Strategy                    QA and testing requirements

  Implementation Roadmap              Development phases

  Standard Operating Procedures       Operational guidelines
  -----------------------------------------------------------------------

## 16. Initial Architectural Decisions

The following are the recommended baseline decisions for planning.

  Area                    Proposed Approach
  ----------------------- -----------------------------------
  Backend                 ASP.NET Core Web API
  Frontend                React + TypeScript
  Database                PostgreSQL
  Data Access             Dapper + Selective EF Core
  Architecture            Modular Monolith
  Multi-Tenancy           Database-per-Tenant
  Deployment              SaaS + Dedicated
  Authentication          Central Identity + Tenant Context
  Authorization           RBAC + Resource Permissions
  Customization           Configuration + Extensions
  API Communication       REST
  Real-time               SignalR
  Background Processing   Hangfire
  Caching                 Redis
  Document Storage        S3-compatible storage

These are planning recommendations and will be formally finalized before
detailed implementation.

## 17. Immediate Next Steps

The next stage will focus on defining detailed functional requirements
for each module.

Recommended sequence:

1.  SaaS Platform & Tenant Management.
2.  Identity, Authentication & Authorization.
3.  Hospital Administration & Configuration.
4.  Patient Management.
5.  Appointment Management.
6.  OPD Management.
7.  IPD Management.
8.  EMR/EHR.
9.  Pharmacy Management.
10. Laboratory Management.
11. Radiology Management.
12. OT Management.
13. Billing & Insurance.
14. Inventory & Procurement.
15. Finance & Accounting.
16. HR & Payroll.
17. MIS & Analytics.
18. Patient and Doctor Portals.

Each module will have a separate detailed Feature Requirement Document
covering:

-   Module objectives.
-   Functional scope.
-   Submodules.
-   Feature-wise requirements.
-   User roles and permissions.
-   Business rules.
-   Workflows.
-   Form fields.
-   Validation rules.
-   Reports.
-   Notifications.
-   Database entities.
-   API requirements.
-   Dependencies.
-   Acceptance criteria.

------------------------------------------------------------------------

**End of Document**

**Document Owner:** Product Development Team\
**Product:** Hospital Management System\
**Version:** 1.0
