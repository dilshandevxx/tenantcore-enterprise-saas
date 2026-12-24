# TenantCore — Organization management for multi-tenant SaaS

> **Planned project · Documentation only**
> This repository contains the design for a future implementation. All examples are hypothetical. There is no runnable software or measured performance yet.

Give organizations separate workspaces, controlled membership and a transparent record of subscription usage.

**Industry** — Business software, enterprise collaboration and subscription services

## The problem

A business application needs to serve companies with different identity providers, plans and permissions. A person can be an administrator in one organization and a guest in another. Mixing those roles in a shared cache or background job could expose information to the wrong company.

### Who would use it

| User | Decision or task |
| --- | --- |
| Organization owner | Invite colleagues, configure sign-in and manage plan limits. |
| Workspace administrator | Grant access to a particular workspace and review changes. |
| Service operator | Investigate failed provisioning and metering without reading customer records. |

## A worked example

An engineer belongs to a design studio and a logistics company. The studio grants export permission while the logistics company allows reading only. The engineer switches workspaces with two tabs open. Each tab must keep its own organization context. If the studio revokes membership while an export is queued, the worker must cancel delivery.

### First release workflow

1. Create two sample companies, invite users and require an explicit organization selection.
2. Map identity provider subjects to memberships and assign roles within a workspace.
3. Authorize a sample document operation against membership and plan entitlement.
4. Record a unique usage event for each metered operation and display the monthly total.
5. Change a plan or revoke access, then review the audit record and any affected jobs.

## Proposed design

Start with a modular application using one database. Resolve organization membership on the server before opening a tenant-scoped transaction. Keep the identity provider responsible for authentication. Store workspace roles and subscription rules in the application.

### Technology choices

| Initial stack | Responsibility |
| --- | --- |
| TypeScript and NestJS | Handle organization context, permissions, membership and metering. |
| PostgreSQL | Enforce tenant-scoped relationships and row-level access rules. |
| Keycloak | Provide a local identity provider for sign-in and federation exercises. |
| React and Docker Compose | Run the administration console and a repeatable two-company sandbox. |

**Later options.** Introduce Redis for bounded entitlement caching only after testing revocation. Integrate a billing sandbox once the usage ledger can be reconciled independently.

### Records and interfaces

Define organizations, users, memberships, workspaces, roles, grants, entitlements, usage events and audit records. Include organization identity in resource relationships and job payloads. Uniquely identify usage by organization, meter and operation ID.

| Proposed interface | Expected behavior |
| --- | --- |
| `POST /organizations/{id}/invites` | Check administrator privileges and available seats. |
| `GET /workspaces/{id}/documents` | List only documents authorized for the current membership. |
| `POST /usage-events` | Accept a trusted operation once and return the existing receipt for retries. |

## Correctness and failure handling

- Default to denied access when context is absent. Recheck membership at job execution and download time.
- Use a transactional seat reservation so simultaneous invites cannot exceed a plan limit.
- Preserve historical usage on plan changes and apply the new rule from its effective date.

### Running the first pilot

Run two fictional organizations with distinct roles and overlapping document names. Use a restricted database account for the application. Audit role changes and denied exports without logging document bodies. If identity services are unavailable, pause new privileged operations.

## Implementation plan

1. Define a role and entitlement matrix with expected allow and deny outcomes.
2. Build local sign-in, invitations and a single protected document resource.
3. Add usage events, seat limits, background exports and an audit view.
4. Test concurrent invitations, membership revocation and month-end usage reconciliation.

**Outside the first release.** Production billing, automated customer data deletion and support staff impersonation.

## Acceptance tests

| Scenario | Expected outcome |
| --- | --- |
| One user opens two organizations | Permissions remain independent in each tab. |
| Two requests claim the final seat | Only one reservation succeeds. |
| The metering worker retries after a timeout | Monthly usage increases once. |

### What to measure

Track authorization matrix coverage, time until revocation takes effect, duplicate usage events and query latency across different tenant sizes. Include negative test results in the release evidence.

### Evidence for the first working release

Publish a repeatable setup with sample inputs, the acceptance test results and a short walkthrough of the example above. Include a failure and recovery path. Record the version, environment, workload and limitations alongside any measurements. Update the status at the top when an implementation is available.
