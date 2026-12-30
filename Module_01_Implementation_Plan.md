# Module 01: SaaS Platform & Tenant Management — Implementation Plan

Sources: `HMS_Module_01_SaaS_Tenant_Management_FRD_v1.0.md`, `HMS_High_Level_Product_Architecture_v1.0.md`.
Sizes are relative: S, M, L, XL.

> **Scope reduced on 2026-12-29.** The product is for hospitals only and is built one feature at a
> time. The base is: tenants, their users and one subscription per tenant, in one shared database.
> Everything from section 1 onwards is the earlier, larger plan, kept for reference. It does not
> describe the current code (see `CLAUDE.md`).

## Progress (2026-12-29)

Done:

- Hospital self-signup with a 14-day trial; login, password change, session refresh and lockout.
- Hospital users (admin / user), managed by the hospital admin.
- Subscription per hospital: monthly or yearly, Razorpay checkout.
- SuperAdmin: hospitals (suspend, users, password reset, extend subscription) and plans.

Removed from the base: properties/branches, departments, roles and permissions, master data,
forgot-password by OTP, receipt PDFs, audit logs and platform reports.

Next: features are picked one by one.

## 1. Where the code stands (before phase 0)

| FRD | Submodule | Today | Gap | Size |
|---|---|---|---|---|
| TM-01 | Platform dashboard | Revenue, plans, activity | Status counts, users, storage, job failures, DB health, filters | M |
| TM-02 | Tenant registration | Self-signup (company, property, owner) | Most hospital fields, hospital code, duplicate checks, verification, "Add tenant" screen | M |
| TM-03 | Onboarding | One synchronous request | Background job, steps, retry, progress | L |
| TM-04 | Tenant management | List, view, edit | 8 statuses, actions, history | M |
| TM-05 | Database provisioning | **None** (one shared database) | Everything | XL |
| TM-06 | Plans | Bed-based price, CSV features | Limits, quarterly cycle, trial days, feature table | M |
| TM-07 | Subscriptions | Per property, trial, Razorpay | Per tenant, grace period, history, upgrade/downgrade, invoices, reminders | L |
| TM-08 | Features & modules | Stored but not enforced | Entitlements, overrides, dependencies, API enforcement | M |
| TM-09 | Usage & limits | None | Collection, limits, alerts, reports | M |
| TM-10 | Lifecycle | Status field | State machine, export, archive, deletion approval | M |
| TM-11 | Dedicated deployments | None | Registry and monitoring | M |
| TM-12 | Audit logs | Tables exist, platform events barely recorded | Append-only audit, viewer | M |
| TM-13 | Notifications | Email/SMS senders, disabled | Events, templates, queue, in-app, WhatsApp | M |

## 2. Target design

### 2.1 Databases

| Platform database (`deosoft_hospital_ms`) | Tenant database (`hms_tenant_{code}`) |
|---|---|
| Tenant registry, contacts, domains, status history | Branches (today's `properties`) |
| Tenant database records, deployments | Departments |
| Plans, modules, features, subscriptions, invoices, payments | Hospital configuration and master data |
| Provisioning jobs and logs, usage metrics | Tenant audit log |
| Platform audit logs and notifications | Later: patients and all clinical data |
| **Identity:** all users, roles, permissions, tokens, login activity | |

- Identity stays central, as the architecture document's "Central Identity + Tenant Context" suggests. Login needs no tenant database, and the current auth code survives.
- Roles get a nullable `tenant_id` (null = system role). This fixes today's leak where one hospital's custom role is visible to all.
- Clinical tables cannot have a foreign key to a user across databases. Module 02 should add a local staff record holding the user id.
- Each tenant database has its own PostgreSQL role that cannot connect to any other tenant database. A separate provisioning credential holds `CREATEDB` and `CREATEROLE`.

### 2.2 Request flow

`JWT tenant_id` → `ITenantDatabaseResolver` (reads `tenant_databases`, cached in memory) → one `NpgsqlDataSource` per tenant → `ITenantUnitOfWork`.

- Two units of work: `IPlatformUnitOfWork` and `ITenantUnitOfWork`. A tenant unit of work without a resolved tenant throws.
- The database name or connection string never comes from the client.
- Connection strings are encrypted at rest (ASP.NET Data Protection now, secrets manager later). The Data Protection keys must be persisted and backed up, or every stored secret becomes unreadable.
- Pools are small per tenant and idle ones are dropped. PostgreSQL's `max_connections` is the first scaling limit; add PgBouncer before it is reached.

### 2.3 Migrations

- Two sets: `Migrations/Platform` and `Migrations/Tenant`, run by separate runners.
- A fan-out job upgrades every tenant database, records each one's version, and keeps going when one fails.
- A tenant on an old schema version is blocked with a maintenance message instead of erroring.

### 2.4 Tenant IDs

The FRD requires UUIDs. Change `tenant_id` from `bigint` to `uuid` **now**: there is no production data, and it touches about 129 references in 29 files. User and other ids stay `bigint`.

### 2.5 Platform authorization

Today any user without a tenant passes every permission check (`RequiresPermissionFilter`). With Finance, Support and Infrastructure Admins that would give each of them everything. Only Super Admin may bypass; other platform roles get explicit `platform.*` permissions.

| Role | Permissions |
|---|---|
| Super Admin | All |
| Platform Admin | Tenants, onboarding, lifecycle, features |
| Finance Admin | Plans, subscriptions, invoices, payments |
| Support Admin | Read tenants, jobs, usage, audit |
| Infrastructure Admin | Databases, deployments, health (no clinical data) |
| Tenant Admin | Own hospital only (today's `TenantOwner`) |

### 2.6 Status rules

```
PENDING → PROVISIONING → TRIAL | ACTIVE
PROVISIONING → PROVISIONING_FAILED → PROVISIONING (retry)
TRIAL → ACTIVE | EXPIRED | SUSPENDED | DEACTIVATED
ACTIVE ⇄ SUSPENDED
ACTIVE → EXPIRED → ACTIVE (renewal)
any operating state → DEACTIVATED → ACTIVE (platform admin only)
```

All changes go through one service that validates the transition, writes `tenant_status_history` and audits it. Only `TRIAL` and `ACTIVE` reach operational modules. No transition deletes a database.

## 3. Phases

Each phase ends with a working, testable system.

### Phase 0 — Groundwork (S)
- Close the open decisions in section 5.
- `git init`; add unit and integration test projects (there are none today).
- Add Serilog, FluentValidation and Hangfire (PostgreSQL storage).
- Restrict platform master-data writes to platform users.

**Done when:** build and tests run from one command.

### Phase 1 — Database split and platform security (XL, P0)
- UUID tenant ids; platform and tenant migration sets; rewrite the baseline (no data to migrate).
- Resolver, data source cache, the two units of work.
- Move branches and departments to the tenant database; rewrite the queries that join them to platform tables (subscription, reporting and tenant services).
- Platform roles and the bypass fix; tenant-scoped roles.
- Audit writer (append-only: the runtime database role gets no `UPDATE` or `DELETE` on it).

**Done when:** an automated test shows that tenant A cannot reach tenant B's data by changing ids, URLs or tokens.

### Phase 2 — Registration and onboarding (L, P0)
- Full registration fields; hospital code generator (`HOSP001`); unique slug, code and email; state and district masters.
- Email or SMS verification (needs real SMTP or SMS credentials).
- Provisioning job, one idempotent step each: create database → migrate → seed → admin account → configuration → activate → welcome message.
- Job statuses, step logs, retry and safe cleanup of partial work.
- Only platform admins add tenants: "Add tenant" creates a `PENDING` tenant and starts the job. Public self-signup (page and `/api/auth/signup`) is removed; the job stays independent of who starts it, so self-signup can return later.
- Screens: Add Tenant wizard, Provisioning Status, Tenant List, Tenant Details.

**Done when:** a platform admin adds a hospital and its admin can log in with no manual database work, and killing the job at any step and retrying gives the same result.

### Phase 3 — Plans and subscriptions (L, P1)
- Plan limits (users, beds, branches, storage), trial days, monthly/quarterly/yearly. Replace bed-based pricing.
- One subscription per tenant instead of one per property.
- All seven statuses, configurable grace period, history.
- Assign, renew, upgrade, downgrade (blocked if current usage exceeds the new limit), extend, cancel, discount.
- GST invoices; keep Razorpay, adding a webhook so a payment is not lost when the browser closes.

**Done when:** expiry moves a tenant through grace to expired with data and invoices intact.

### Phase 4 — Features and modules (M, P1)
- `modules`, `features`, `plan_module_features`, `tenant_module_features` with effective dates and dependencies.
- `[RequiresFeature]` on the API, the same entitlement list driving the menu.

**Done when:** a disabled module returns 402 from the API, not only a hidden menu item.

### Phase 5 — Lifecycle and audit (M, P1)
- Status service from 2.6; suspend, reactivate, deactivate, archive.
- Audited tenant data export; deletion request with approval (no automatic deletion).
- Audit log viewer with all FRD fields.

**Done when:** suspension blocks existing sessions within a minute and reactivation restores them.

### Phase 6 — Usage and limits (M, P2)
- Nightly collection per tenant; limits checked when users or branches are created.
- Threshold alerts, history, usage screen. Bed counts stay zero until the IPD module exists.

### Phase 7 — Deployments, notifications, dashboard (L, P2)
- Dedicated deployment registry: domain, SSL expiry, version, health, backup status. No infrastructure automation.
- Notification events over email, SMS and in-app; WhatsApp once a provider is chosen.
- Scheduled backups and a **tested restore**. Do this before the first real hospital even if the rest of the phase waits.
- Dashboard with every TM-01 metric and filter.

## 4. APIs, screens and acceptance

- Endpoints follow FRD section 7 (`/api/platform/...`), replacing today's `/api/admin/...` and `/api/tenants` platform routes. Tenant self-service stays under `/api/tenants/me`.
- The `/superadmin` area becomes the platform portal with FRD section 8 navigation.

| FRD acceptance criterion | Phase |
|---|---|
| 1–3 Register, unique ID, no duplicates | 2 |
| 4–7 Provisioning, migrations, admin account, controlled activation | 2 |
| 8–9 Server-side resolution, isolation | 1 |
| 10 Plans | 3 |
| 11 Module toggles | 4 |
| 12 Usage limits | 6 |
| 13 Suspend and reactivate | 5 |
| 14 Dedicated deployments | 7 |
| 15 Auditable | 1, 5 |
| 16 Safe retry | 2 |
| 17 Expiry keeps data | 3 |

## 5. Decisions

### Settled

| Question | Decision |
|---|---|
| Database credentials for provisioning | The project owner creates a role with `CREATEDB` and `CREATEROLE` and supplies it through `appsettings.json` as `ConnectionStrings:ProvisioningConnection`. Development uses a local PostgreSQL until then. |
| UI stack | Stays on Tailwind. |
| Tenant creation | Platform admin only, for now. |

### Open

| Question | Recommendation |
|---|---|
| State management and forms: Zustand, React Hook Form, Zod (architecture doc) or today's Context and Formik? | Keep today's; use TanStack Query for new screens. |
| Redis now? | No. In-memory cache until there is more than one API server. |
| Project names `HospitalOS.*` or `Hms.*`? | Keep `Hms.*`. |
| Prices, trial length, grace period, GST rate | Business decision; needed for phase 3. |
| Does a dedicated deployment run its own platform database? | Yes, so it works without the SaaS platform. |

## 6. Main risks

- **Migrations across many databases:** one failure must not stop the rest; test upgrades on a copy first.
- **No cross-database transactions:** onboarding depends on idempotent steps, not rollback.
- **Connection exhaustion:** see 2.2.
- **Scope:** FRD priorities put P0 in phases 1–2. A first release could stop after phase 5, plus backups.
