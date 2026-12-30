# Module 02: Identity, Authentication & Authorization – FRD v1.0

**Product:** Multi-tenant Hospital Management System (India)  
**Baseline stack:** ASP.NET Core Web API, React + TypeScript, PostgreSQL  
**Architecture baseline:** Modular monolith, tenant database isolation, configuration-driven workflows.

## 1. Purpose
User directory and related workflows for hospital operations.

## 2. Submodule and functional scope
User directory; tenant memberships; invitations; login/logout; password reset; MFA; rotating refresh tokens; session/device management; RBAC; branch/department/resource scopes; delegated access; security events and login history.

## 3. Functional requirements
- User directory.
- Tenant memberships.
- Invitations.
- Login/logout.
- Password reset.
- Mfa.
- Rotating refresh tokens.
- Session/device management.
- Rbac.
- Branch/department/resource scopes.
- Delegated access.
- Security events and login history..

## 4. Logical database entities
`platform_users, tenant_users, memberships, roles, permissions, role_permissions, user_roles, sessions, refresh_tokens, mfa_methods, login_attempts, security_events, invitations, delegated_access.`

## 5. Key UI screens
Login/MFA, user directory, invitation, user profile, role matrix, permission scopes, active sessions, security history.

## 6. Acceptance criteria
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


## 7. Sign-off checklist
- [ ] Product owner approves scope and priorities.
- [ ] Hospital stakeholders validate workflows.
- [ ] Security/privacy review completed.
- [ ] Database and API design reviewed.
- [ ] Acceptance criteria converted into test cases.
- [ ] Dependencies and external integrations confirmed.
