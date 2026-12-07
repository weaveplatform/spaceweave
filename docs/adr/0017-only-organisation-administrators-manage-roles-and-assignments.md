# 0017: Only organisation administrators manage custom roles and role assignments

Status: Accepted

## Problem statement

Whoever can create roles or grant them can give themselves anything. The decision is who may change
roles and assignments, and how an organisation is kept from locking itself out.

## Context

- **Jamf Pro** lets administrators manage accounts but refuses to grant a privilege, access level or site
  the requester doesn't hold
  ([accounts](https://developer.jamf.com/jamf-pro/reference/get_v1-accounts-id)).
- **Identity** gives admins a separate Entra registration, phishing-resistant MFA and step-up for
  sensitive actions ([identity](../architecture/identity.md)).
- **spaceweave serves one organisation** per deployment; its central IT team runs access.

## Options

### Option A: Only organisation administrators

**Pros**
- One place to look for every change to access; simplest to audit.

**Cons**
- Site teams ask central IT for every grant.

### Option B: Delegated administration without escalation

Site administrators assign roles within their site, only roles whose permissions they hold there.

**Pros**
- Site teams run their own access.

**Cons**
- Escalation rules must be exact, and tested, before anyone relies on them.

## Recommendation

Option A for now, as chosen. Option B can be added later without changing stored assignments.

## Decision

- Creating, changing or deleting a custom role, and creating or removing any assignment, needs
  `role.manage` or `role.assign` at **organisation** scope. Both are organisation-only permissions, held by
  the built-in Organisation administrator role.
- These actions need step-up, like changing policy ([identity](../architecture/identity.md#policies)).
- **The last organisation administrator can't be removed**, by deleting the assignment, disabling the
  person or removing them from the mapped group. A change that would leave none is refused.
- Every change is written to the audit log in the same transaction, with the before and after.
- Built-in roles can't be changed by anyone.
- Nobody can assign a role to themselves, so the duties kept apart between Organisation administrator
  and Privacy officer stay apart
  ([0021](0021-enforce-privacy-and-information-barriers-as-guardrail-policies.md)).

## Consequences

- Site teams need central IT to grant access.
- Delegated administration (Option B) stays a recorded future option.

## Verification

Planned:
- Tests that non-organisation-scope holders of every built-in role get 403 on role and assignment
  changes.
- Tests that removing the last organisation administrator, by each route, is refused.

## References

- [Authorization architecture: administration](../architecture/authorization.md#administration)
