# Authorization

How spaceweave decides what a person, a group member or an application may do, and where. Permissions
are granted through roles, roles are assigned at a place, and a grant at a place reaches everything
beneath it. Cedar makes every decision, inside the Go server, through one authorizer.

This document describes the proposed design. The choices still open are played back, with diagrams, in
[authorization patterns](authorization-patterns.md). The decisions are
[ADR 0013](../adr/0013-decide-authorization-with-cedar-behind-one-authorizer.md) to
[ADR 0017](../adr/0017-only-organisation-administrators-manage-roles-and-assignments.md).

![Authorization model](diagrams/authorization-model.drawio.svg)

Source: [`diagrams/authorization-model.drawio`](diagrams/authorization-model.drawio)

## Model

| Concept | What it is | Who defines it |
|---|---|---|
| **Permission** | One thing someone may do, such as `floorplan.publish`. It is also the Cedar action | spaceweave, in code ([ADR 0014](../adr/0014-define-permissions-as-a-catalogue-and-roles-as-permission-sets.md)) |
| **Role** | A named set of permissions, with no scope. **Built-in** roles ship with spaceweave and can't be edited; **custom** roles are created by the organisation | spaceweave; organisation administrators |
| **Principal** | Who receives a role: a **user**, a **group** (an Entra group by SCIM, or a team kept in spaceweave), or an **application** (a script or integration) | Entra and SCIM; administrators |
| **Scope** | Where an assignment applies: the organisation, a site, a building or a level. It covers everything beneath ([ADR 0015](../adr/0015-grant-roles-at-a-scope-that-cascades-down-the-place-hierarchy.md)) | The place hierarchy |
| **Role assignment** | A principal holds a role at a scope, with its source (`direct` or `group-mapping`) and an optional expiry | Organisation administrators ([ADR 0017](../adr/0017-only-organisation-administrators-manage-roles-and-assignments.md)) |

The rules that follow from it:
- **Effective permissions are a union.** A person holds every permission of every role assigned to them
  or to a group they are in, at that assignment's scope. Nothing narrows a grant lower down.
- **Roles never deny.** The only denials are the fixed guardrails below and the default: anything not
  granted is refused.
- **Scope belongs to the assignment, not to the person.** The same person can administer London and
  only view Manchester. Jamf Pro can't express this, because its accounts carry a single site.
- **Roles cover administering places and acting for others.** Booking for yourself is governed by
  booking rules and entitlements, so every member of staff can book where those rules allow.
  Booking for one named person is `Delegation`, which stays separate.

## The cascade

![The cascade](diagrams/authorization-cascade.drawio.svg)

Source: [`diagrams/authorization-cascade.drawio`](diagrams/authorization-cascade.drawio)

Every place records its parent. In Cedar, each place is an entity whose `parents` is the place above
it, and the `in` operator follows parents transitively:
- the London site's facilities group holds **Site administrator** at `Site::"london"`;
- a request to publish the plan for level 3 of building B1 names `FloorPlan::"…"` as the resource;
- its parents are `Level::"l3"` → `Building::"b1"` → `Site::"london"` → `Organisation::"…"`;
- `resource in Site::"london"` is true, so the grant applies.

A grant covers places added later without copying anything, and a building moved to another site takes
the new site's grants.

| Resource | Its parent in Cedar |
|---|---|
| `Organisation` | none |
| `Site` | `Organisation` |
| `Building` | `Site` |
| `Level` | `Building` |
| `FloorPlan`, `FloorPlanRevision` | `Level` |
| `Space` | `Level`, or a parent `Space` |
| `BookableResource` | its `Space` |
| `Booking` | its `BookableResource` |
| `AllocationPolicy`, `Rule`, `Closure` | the scope it is attached to |

## Cedar entities and policies

**Principals:**
- `User`, whose parents are the `Group`s it is in;
- `Group`;
- `Application`.

**Attributes the guardrails read:** a user's `status` and an application's `kind`.

**Context:** each request carries a `context` with:
- `stepUp`: whether the token's `acrs` claim holds the step-up authentication context;
- `via`: whether the request came by session, token or the assistant.

**Policies come from two places:**
- **Guardrails:** fixed `forbid` policies in `.cedar` files in the binary.
- **Grants:** one `permit` per assignment that applies to the principal, compiled for the request
  ([ADR 0016](../adr/0016-compile-role-assignments-into-cedar-policies-per-request.md)).

```cedar
// Compiled from assignment a-91: the Facilities London group holds Site administrator at London.
@assignment("a-91") @role("site-administrator")
permit (
  principal in Group::"0d2c…",
  action in [Action::"floorplan.publish", Action::"booking.manage", Action::"place.manage"],
  resource in Site::"5b7e…"
);

// Guardrail: nothing is allowed for a disabled account, whatever it holds.
@id("disabled-users")
forbid (principal is User, action, resource)
when { principal.status != "active" };

// Guardrail: the four sensitive actions need step-up.
@id("step-up")
forbid (principal, action in Action::"step-up-required", resource)
unless { context.stepUp };
```

Cedar denies by default, and a satisfied `forbid` overrides every `permit`. A policy that errors is
skipped by Cedar; the authorizer treats any error as a deny and logs it.

## Request flow

![Authorization request flow](diagrams/authorization-request-flow.drawio.svg)

Source: [`diagrams/authorization-request-flow.drawio`](diagrams/authorization-request-flow.drawio)

1. Authentication puts the principal on the request: a user from the session, or an application from
   its token.
2. The handler resolves the target object first, so the check is about this booking or this plan and
   not about the route. This is the BOLA defence (threat T5 in the [threat model](threat-model.md)).
3. It calls `Authorize(ctx, action, resource)`. The authorizer then:
   - loads, through the identity store:
     - the principal and its groups;
     - the principal's assignments and its groups' assignments, with each role's permissions;
     - the resource and its ancestors, from the places' ancestor index;
   - compiles the assignments into policies and adds the guardrails;
   - calls `cedar.Authorize`.
4. **Allow:** the handler does the work. The audit entry, written in the same transaction, records the
   reasons, which are the assignment ids that allowed it.
5. **Deny:** the request gets a `403` problem response. Denials of writes are logged with the action and
   resource.

Within one request, the principal, its groups and its assignments are loaded once and reused for every
check. Nothing is cached across requests in the first version, so a revoked assignment takes effect on
the next request.

## List filtering

Cedar answers one request at a time, so "which bookings can I see?" isn't asked object by object.
`Scopes(ctx, action)` returns the places where the principal holds the action, worked out from the same
assignments as `Authorize`. It returns one of:
- everywhere, from an organisation-wide assignment;
- a set of sites, buildings and levels.

The list query becomes a predicate on the rows' ancestor columns, such as
`WHERE site_id IN (…) OR building_id IN (…) OR level_id IN (…)`.

**Keeping the two in step:**
- A property test generates place trees and assignments and checks that `Authorize` allows exactly the
  objects that `Scopes` returns.
- Guardrails that depend on an object's own attributes can't be pushed into SQL. A list endpoint that
  such a guardrail affects re-checks each returned row with `Authorize`.

The alternatives are in [authorization patterns](authorization-patterns.md#c-list-filtering).

## Guardrails

These are fixed `forbid` policies that no role can override:

| Guardrail | Rule |
|---|---|
| Disabled people | Nothing is allowed for a user whose status isn't `active`, such as after SCIM `active: false` |
| Step-up | Publishing an allocation plan, changing policy, exporting personal data and rotating webhook secrets need the step-up context ([identity](identity.md#policies)) |
| Applications | An application can't hold `role.*` or `user.*` permissions, so a script can't change who has access |
| Assistants | A request through the assistant (MCP) can't use step-up actions |
| Personal data | Reading one person's presence signals is refused for everyone ([personal data](personal-data.md)) |

## Administration

- Only organisation administrators create custom roles and make or remove assignments. Those are the
  organisation-only permissions `role.manage` and `role.assign`
  ([ADR 0017](../adr/0017-only-organisation-administrators-manage-roles-and-assignments.md)).
- These changes need step-up.
- The last organisation administrator can't be removed, by any route.
- Every change is audited, with the before and after.
- Built-in roles can't be changed.

## Groups and SCIM

- **Entra groups** arrive by SCIM, with their members. An administrator assigns a role to a group in
  the same way as to a person.
- **Teams kept in spaceweave**, such as delivery teams, are groups too. They have dates and their own
  members.
- **Removal by SCIM** takes effect on the next request:
  - a person who leaves a group loses that group's grants;
  - a deactivated person is stopped by the disabled-people guardrail.
- **Each assignment keeps its source** (`direct` or `group-mapping`), so an access review can tell a
  grant made in spaceweave from one that follows Entra.

## API shape

The API follows Jamf Pro's shape, with scope moved onto each grant and stable ids:

| Jamf Pro | spaceweave admin API |
|---|---|
| `GET /v1/api-role-privileges`: a list of privilege strings | `GET /permissions`: `{id, title, description, group, scopes, stepUp, deprecated}` |
| `/v1/api-roles`: `{id, displayName, privileges[]}` | `/roles`: `{id, name, description, permissions[], builtIn, version}`. Built-in roles are read-only |
| Account `privilegeLevel`, `accessLevel` and a single `siteId` | `/role-assignments`: `{id, principal{type, id}, roleId, scope{type, id}, source, expiresAt}`, filtered by principal, role or scope |
| API integrations hold roles in their own model | Applications are principals and receive role assignments like people |
| none | `GET /principals/{type}/{id}/effective-permissions?scope=`: what someone can do at a place, with the assignments behind it |
| none | `POST /authorization/check` `{principal, action, resource}` → `{decision, reasons[]}`: the "why can (or can't) they?" tool for administrators |

Writes use optimistic concurrency (a `version` on roles), as the other admin resources do.

## Permission catalogue (draft)

Ids are stable, so a rename is never needed. The "Where" column says whether a permission can be
granted at a place or only at organisation level.

| Group | Permission | Where | Step-up |
|---|---|---|---|
| Places | `place.view`, `place.manage`, `place.hours.manage` | place | |
| Floor plans | `floorplan.view`, `floorplan.draft`, `floorplan.publish` | place | |
| Resources | `resource.manage`, `label.manage` | place; `label.manage` organisation only | |
| Bookings | `booking.view.all`, `booking.manage`, `booking.approve`, `checkin.override` | place | |
| Allocation | `allocation.simulate`, `allocation.publish`, `allocation.policy.manage`, `neighbourhood.manage`, `assignment.manage` | place | `allocation.publish`, `allocation.policy.manage` |
| Rules | `rule.manage`, `quota.manage`, `entitlement.manage` | place | `rule.manage` |
| Reports and data | `utilisation.view`, `data.export` | place; `data.export` organisation only | `data.export` |
| People and access | `user.view`, `group.manage`, `role.manage`, `role.assign`, `audit.view` | organisation only | `role.manage`, `role.assign` |
| Integrations | `integration.manage`, `webhook.manage`, `webhook.secret.rotate`, `branding.manage` | organisation only | `webhook.secret.rotate` |

**Built-in roles (draft):**

| Role | Usually assigned at | Holds |
|---|---|---|
| Organisation administrator | organisation | everything |
| Site administrator | a site, building or level | every place permission |
| Floor-plan editor | a site, building or level | `place.view`, `floorplan.*`, `resource.manage` |
| Booking administrator | a site, building or level | `place.view`, `booking.*`, `checkin.override` |
| Captain | a level | `place.view`, `booking.view.all`, `checkin.override`, `neighbourhood.manage` |
| Auditor | organisation | every `*.view`, `utilisation.view`, `audit.view` |

## Operations

- **Versions:**
  - cedar-go is pinned, with v1.9.4 the current release, and updated by Dependabot.
  - The guardrail policies are versioned with the binary.
- **Validation:** CI validates every embedded policy, and a sample of compiled ones, against the Cedar
  schema generated from the catalogue. It uses cedar-go's experimental validator, in tests only.
- **Not used:** cedar-go's experimental `x/exp/batch`. Policy templates aren't available in cedar-go.
- **Cost:**
  - Each check loads a handful of rows, all on indexed lookups: the principal, its groups and their
    assignments, and four or five ancestors.
  - Within a request the principal, its groups and its assignments are reused.
  - If profiling shows it is needed, a per-user cache can be added, invalidated by an assignment
    version.
- **Explaining decisions:** the `check` endpoint and the audit log both report the policy ids that
  decided, and each policy id names an assignment.

## Sources

- Cedar:
  [authorization](https://docs.cedarpolicy.com/auth/authorization.html);
  [operators, including `in`](https://docs.cedarpolicy.com/policies/syntax-operators.html);
  [entities](https://docs.cedarpolicy.com/policies/syntax-entity.html);
  [implementing roles](https://docs.cedarpolicy.com/bestpractices/bp-implementing-roles.html);
  [templates](https://docs.cedarpolicy.com/policies/templates.html);
  [validation](https://docs.cedarpolicy.com/policies/validation.html)
- [cedar-go](https://github.com/cedar-policy/cedar-go) and its
  [releases](https://github.com/cedar-policy/cedar-go/releases)
- Jamf Pro:
  [API roles and clients](https://learn.jamf.com/r/en-US/jamf-pro-documentation-current/API_Roles_and_Clients);
  [user accounts and groups](https://learn.jamf.com/r/en-US/jamf-pro-documentation-current/Jamf_Pro_User_Accounts_and_Groups);
  [sites](https://learn.jamf.com/r/en-US/jamf-pro-documentation-current/Sites);
  [API role](https://developer.jamf.com/jamf-pro/reference/getoneapirole) and
  [privilege](https://developer.jamf.com/jamf-pro/reference/get_v1-api-role-privileges) reference;
  [Go SDK](https://github.com/deploymenttheory/go-sdk-jamfpro-v2)
- [OWASP API1:2023 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/)
