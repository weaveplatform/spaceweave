# Authorization

How spaceweave decides who may do what, to which record, and through which channel, across all nine
pillars of the [domain model](../research/market/domain-model.md). It covers:
- people booking for themselves and for others;
- captains, approvers, hosts and receptionists;
- workplace, allocation, integration and privacy administrators;
- groups, delegates and assistants;
- scripts, kiosks, connectors and spaceweave's own workers.

Cedar makes every authorization decision, in process, through one authorizer. This document is the
proposed design. The choices still open are played back with diagrams in
[authorization patterns](authorization-patterns.md), and the decisions are
[ADR 0013](../adr/0013-decide-authorization-with-cedar-behind-one-authorizer.md) to
[ADR 0021](../adr/0021-enforce-privacy-and-information-barriers-as-guardrail-policies.md).

![Authorization landscape](diagrams/authorization-landscape.drawio.svg)

Source: [`diagrams/authorization-landscape.drawio`](diagrams/authorization-landscape.drawio)

## Three layers, in order

Every call passes three checks. Each layer answers a different question, and none stands in for
another.

| Layer | Question | Decided by | Example refusal |
|---|---|---|---|
| **1. Channel ceiling** | What may this credential do at all? | The token or credential: the Entra app roles and scopes on a script's token, a device's binding to its space, an assistant's delegated grant | A kiosk asking to cancel a booking; a script with a venue-scoped client asking about another venue |
| **2. Authorization** | May this principal do this action to this record? | Cedar: role grants, relationship policies and guardrails ([ADR 0013](../adr/0013-decide-authorization-with-cedar-behind-one-authorizer.md)) | A London booking administrator cancelling a Manchester booking; anyone reading one person's raw presence |
| **3. Business rules** | Is this booking allowed, now, under the organisation's rules? | The rules engine: `Rule`, `Quota`, `Entitlement`, `OperatingHours`, `Closure`, `CapacityLimit`, `Approval` ([ADR 0019](../adr/0019-separate-authorization-from-booking-rules.md)) | A third parking day this week over a quota; a desk on a closed floor; a room that needs approval |

Authorization never counts and never looks at the calendar. The rules engine never decides who someone
is or what they administer. The one place they meet is that an `Entitlement`'s audience, or an
`Approval`'s approver, can name a **role**: the rules engine then asks the authorizer whether the person
holds that role there.

## Who acts

| Principal | Arrives as | How it gets permissions |
|---|---|---|
| **Person** | An Entra sign-in through the web app, Teams app or Outlook add-in, or through the assistant (MCP) | The **member baseline** that every active person has; **role assignments** to them or their groups; **relationship policies** (their own bookings, delegations, visits they host) |
| **Group** | SCIM (org teams, with `parent` for nesting) or spaceweave (delivery teams, dated) | Role assignments. Members inherit them while their membership is current |
| **ApiClient** | Entra client credentials (scripts, Terraform, CI, workflow tools) | Role assignments, bounded by the client's scopes (venue or organisation), its Entra app roles and its rate-limit tier ([ADR 0020](../adr/0020-bound-non-human-principals-by-their-channel.md)) |
| **Device** | A device credential issued by spaceweave: kiosks, room displays, docks | A fixed policy: status and check-in for resources in the `Space` it is installed in. No roles |
| **Connector** | Its protocol: the SCIM bearer, Graph change notifications, sensor webhooks, the HR feed | A fixed policy per connector kind, for example calendar sync may create and change bookings with `source: calendar` on calendar-backed resources. No roles |
| **System job** | Worker and solver pods: allocation runs, release, retention, top-ups | A fixed policy per job type, and acting *for* the admin who started it where there is one. No roles |

Two things are **not** principals:
- **The assistant** is a channel. It acts as the signed-in person, with the person's permissions, minus
  step-up actions; its client id is audited ([identity](identity.md#callers)).
- **A delegate** acting for someone is a person acting under a `Delegation`. The booking records both
  the owner and the acting delegate.

A **guest** never signs in, so has no permissions. A guest is a `Beneficiary` of a `Visit`, and their
host and the reception desk act for them.

## What is protected

Every record has a place in one of two trees. Some records hang from both.

**The place tree**, which Cedar's `in` follows:
- `Organisation` → `Venue` (a site) → `Building` → `Level` → `Space` (spaces nest) → `BookableResource`;
- `FloorPlan` and `FloorPlanRevision` hang from their `Level`, and `Device` from its `Space`;
- a `Neighbourhood` is an extra parent of each desk and room in it, for its dated membership;
- a `Collection`, if adopted, is an extra parent of the venues or buildings in it
  ([patterns B](authorization-patterns.md#b-scope-shape)).

**The people tree:**
- `Person` → its `Group`s, which can nest (`Group.parent`);
- a person's `BookingIntent`, `Booking`, `BookingOccurrence`, `Visit`, `Vehicle`, `Placement`,
  `WaitlistEntry` and `Delegation` belong to them (owner, beneficiary or host).

**Records on both trees:** a `Booking` is at a resource and has an owner, and a `Placement` is at a
resource and is for a person. A rule can then say "bookings in London" or "bookings of the Trading
group".

**Records attached to a scope:** `AllocationPolicy`, `AllocationCycle`, `Rule`, `Quota`, `Entitlement`,
`OperatingHours`, `Closure`, `CapacityLimit`, `CollaboratorAllocation` and `ProximityConstraint`. Each
hangs from the venue, building, level or space it applies to, so whoever administers that place
administers its configuration.

**Organisation-wide records:** `Brand`, `KindDefinition` settings, `Label` sets, `Connector`,
`Credential`, `ApiClient`, `Device` registration, `WebhookSubscription`, `RetentionPolicy`, roles and
role assignments, and the audit log.

## Where permissions come from

| Source | Defined by | Example |
|---|---|---|
| **Member baseline** | spaceweave, in a code-owned policy | Every active person may view places, book for themselves, manage their own bookings, intents, vehicles and delegations, and host visits |
| **Relationship policies** | spaceweave, in code-owned policies ([ADR 0018](../adr/0018-authorize-ownership-delegation-and-hosting-with-relationship-policies.md)) | A delegate with "book for" may book for the person who delegated it, between its dates; a host may manage their visit; an approver sees the approvals routed to them |
| **Role assignments** | Organisation administrators ([ADR 0017](../adr/0017-only-organisation-administrators-manage-roles-and-assignments.md)) | Facilities London holds Workplace administrator at the London venue |
| **Fixed principal policies** | spaceweave, in code | A kiosk in Space S may record check-ins for resources in S |
| **Guardrails** (`forbid`) | spaceweave, in code ([ADR 0021](../adr/0021-enforce-privacy-and-information-barriers-as-guardrail-policies.md)) | Nobody reads one person's raw presence signals |

Decisions follow Cedar's rules:
- nothing is allowed unless something permits it;
- any guardrail that matches denies, whatever else permits.

Roles only grant; there is no deny role.

## Role assignments

An assignment gives a principal a role at a **scope**
([ADR 0015](../adr/0015-scope-role-assignments-by-place-kind-and-audience.md)). A scope has up to
three parts, each optional except where:

| Part | What it limits | Examples |
|---|---|---|
| **Where** (required) | One node of the place tree, and everything beneath: the organisation, a venue, building, level, space or neighbourhood | London venue; level 3 of B1; the Trading neighbourhood |
| **What** | Kinds and labels, the same language as a `Selector` | `parking_bay`; `parking_bay` with `ev-charging`; `event_space` |
| **Whose** | An audience group, for records that belong to people | bookings and intents of the members of Sales |

For example:
- **Parking administrator:** Booking administrator at the organisation, for `parking_bay`.
- **Neighbourhood captain:** Captain at the Trading neighbourhood.
- **Team lead:** Booking administrator at the organisation, whose audience is the Sales team.
- **Event-space coordinator:** Workplace administrator at the London venue, for `event_space`.

Each assignment also records:
- its source: `direct`, `group-mapping` (from a mapped Entra group) or `entra-app-role` (from an
  application's token);
- an optional expiry.

Effective permissions are the union of a principal's own assignments and those of every group it is
currently in.

## Cedar model

| Entity type | Parents | Attributes used by policies |
|---|---|---|
| `Person` | its current `Group`s | `status`, `primaryVenue` |
| `Group` | parent `Group` | `kind` (org team, delivery team), `from`, `until` |
| `ApiClient`, `Device`, `Connector`, `Job` | none | `scopes`, `space` (device), `kind` |
| `Organisation`, `Venue`, `Building`, `Level`, `Space`, `Neighbourhood` | the place above; neighbourhoods under their building | none |
| `BookableResource` | its `Space`, its current `Neighbourhood`s | `kind`, `labels`, `calendarBacked` |
| `Booking`, `BookingOccurrence`, `Hold`, `WaitlistEntry` | the resource (or the selector's scope) | `owner`, `actingDelegate`, `beneficiary`, `visibility`, `source` |
| `Visit` | its venue | `host` |
| `BookingIntent`, `Placement`, `Vehicle`, `Delegation` | the venue, resource or none | `owner` or `person` |
| `AllocationPolicy`, `Rule`, `Closure` and the other scoped configuration | the scope it applies to | `state` (draft or published), `sensitive` |
| `OccupancySignal`, `CollaborationInferenceSignal` | the target place | `granularity`, `person` (when there is one) |

**Context**, built per request:
- `channel`: web, teams, outlook, mcp, api, device, connector or job;
- `stepUp`: whether the token's `acrs` claim holds the step-up context;
- `now`: a Cedar `datetime`, so delegations and memberships can be checked against their dates;
- `actingFor`: the person a delegate is acting for;
- `clientScopes`: the scopes on a client credential.

**Policies** come from four places:
- the **code-owned** policies (member baseline, relationships, fixed principals, guardrails), embedded
  as `.cedar` files;
- one **compiled** `permit` per role assignment that applies to the principal
  ([ADR 0016](../adr/0016-compile-role-assignments-into-cedar-policies-per-request.md));
- nothing written by administrators directly.

```cedar
// Compiled from assignment a-140: Car parks team holds Booking administrator at the organisation,
// for parking bays only.
@assignment("a-140") @role("booking-administrator")
permit (
  principal in Group::"7f1e…",
  action in [Action::"booking.view.details", Action::"booking.manage", Action::"checkin.override"],
  resource in Organisation::"…"
) when { resource.kind == "parking_bay" };

// Relationship: a delegate with "book for" acts for the person who granted it, while it is valid.
@id("delegation-book-for")
permit (principal, action in Action::"booking.createFor", resource)
when {
  context has actingFor &&
  principal in context.actingFor.delegates.bookFor &&
  resource.owner == context.actingFor
};

// Guardrail: nobody, of any role, reads one person's raw presence.
@id("no-individual-presence")
forbid (principal, action == Action::"signal.view", resource is OccupancySignal)
when { resource has person };
```

`delegates.bookFor` is a set the authorizer fills from the current `Delegation` records. The authorizer
treats any policy error as a deny and logs it.

## Permission catalogue (draft)

Every permission is a Cedar action with a stable dotted id
([ADR 0014](../adr/0014-define-permissions-as-a-catalogue-and-roles-as-permission-sets.md)). The
"Where" column says whether it can be granted at a place or only at the organisation.

**Organisation and branding** (organisation only):

| Permission | Step-up |
|---|---|
| `brand.draft` | |
| `brand.publish` | |
| `kind.settings.manage` | |
| `label.manage` | |

**Places and floor plans** (place):

| Permission | Step-up |
|---|---|
| `place.view` | |
| `place.manage` | |
| `floorplan.import` | |
| `floorplan.review` (revision mappings) | |
| `floorplan.publish` | |
| `layout.edit` | |
| `level.close` (a refit) | |
| `neighbourhood.manage` | |

**Bookable** (place):

| Permission | Step-up |
|---|---|
| `resource.manage` | |
| `resource.status.set` | |

**Space allocation** (place):

| Permission | Step-up |
|---|---|
| `allocation.cycle.manage` | |
| `allocation.intent.view` | |
| `allocation.run` (including simulate) | |
| `allocation.plan.adjust` | |
| `allocation.plan.publish` | yes |
| `allocation.policy.draft` | |
| `allocation.policy.publish` | yes |
| `assignment.manage` | |
| `collaborator.manage` | |
| `proximity.manage` | |
| `proximity.sensitive.manage` (organisation only) | yes |

**Bookings** (place):

| Permission | Step-up |
|---|---|
| `booking.view.busy` | |
| `booking.view.details` | |
| `booking.createFor` | |
| `booking.manage` | |
| `booking.approve` | |
| `waitlist.manage` | |
| `checkin.override` | |
| `visit.manage` | |
| `vehicle.view` | |

**Rules and availability** (place):

| Permission | Step-up |
|---|---|
| `rule.manage` | yes |
| `quota.manage` | |
| `entitlement.manage` | |
| `hours.manage` | |
| `closure.manage` | |
| `capacity.manage` | |

**People and access** (organisation only):

| Permission | Step-up |
|---|---|
| `person.view` | |
| `group.manage` (delivery teams) | |
| `delegation.manage` (other people's) | |
| `role.manage` | yes |
| `role.assign` | yes |

**Integration** (organisation only):

| Permission | Step-up |
|---|---|
| `connector.manage` | |
| `credential.rotate` | yes |
| `sync.issue.resolve` | |
| `device.manage` | |
| `apiclient.manage` | |
| `signal.view` (aggregated) | |

**System events and history** (organisation only, except `utilisation.view`, which can be granted at a
place):

| Permission | Step-up |
|---|---|
| `audit.view` | |
| `webhook.manage` | |
| `webhook.secret.rotate` | yes |
| `delivery.redeliver` | |
| `retention.manage` | |
| `legalhold.manage` | yes |
| `utilisation.view` (place) | |
| `export.aggregate` | |
| `export.personal` (subject access) | yes |

The member baseline (book for yourself, manage your own records) needs no permission from a role.

## Built-in roles (draft)

| Role | Usually assigned at | Covers |
|---|---|---|
| Organisation administrator | organisation | everything except the privacy-officer permissions |
| Workplace administrator | a venue or building | places, floor plans, bookable resources, availability and booking administration there |
| Floor-plan manager | a venue, building or level | `place.view`, `floorplan.*`, `layout.edit`, `resource.manage` |
| Allocation manager | a venue | `allocation.*`, `assignment.manage`, `collaborator.manage`, `proximity.manage` |
| Booking administrator | a venue, kind or audience | `booking.*`, `waitlist.manage`, `checkin.override` |
| Approver | a place and kind | `booking.view.details`, `booking.approve` |
| Captain | a neighbourhood or level | `booking.view.details`, `checkin.override`, `resource.status.set` |
| Receptionist | a venue | `visit.manage`, `booking.view.busy`, `checkin.override` |
| Integration administrator | organisation | `connector.*`, `credential.rotate`, `sync.issue.resolve`, `device.manage`, `apiclient.manage`, `webhook.*` |
| Privacy officer | organisation | `retention.manage`, `legalhold.manage`, `export.personal`, `proximity.sensitive.manage`, `audit.view` |
| Auditor | organisation | read-only: every `*.view` except personal-data exports, plus `audit.view` |

Keeping the privacy permissions out of Organisation administrator separates duties: the person who runs
the estate is not the person who can export someone's records or see why two teams are kept apart.

## Guardrails

Fixed `forbid` policies that no role overrides
([ADR 0021](../adr/0021-enforce-privacy-and-information-barriers-as-guardrail-policies.md)):

| Guardrail | Rule | Why |
|---|---|---|
| Inactive people | Nothing is allowed for a person whose status isn't `active` | SCIM `active: false` ends access on the next request |
| Step-up | Actions marked step-up need `context.stepUp` | [Identity: admin policy](identity.md#policies) |
| Assistant | Step-up actions and `role.*` are refused through MCP; bookings and cancellations need the person's confirmation | Threat T11 |
| Application ceiling | An `ApiClient` can't act outside its scopes, and never holds `role.*`, `person.view` or `export.personal` | [ADR 0020](../adr/0020-bound-non-human-principals-by-their-channel.md) |
| Raw presence | No one reads an `OccupancySignal` about one person; aggregates only | [Personal data](personal-data.md#design-choices-that-follow) |
| Collaboration inference | No one reads `CollaborationInferenceSignal`; only the allocation job uses it | Profiling stays inside the run |
| Personal exports | `export.personal` produces subject-access responses only, and every use is audited | Exports are aggregated or pseudonymised otherwise |
| Information barriers | A `ProximityConstraint` marked sensitive is visible only with `proximity.sensitive.manage`; others see only its effect on a plan | Its reason may itself be confidential |
| Private bookings | A booking with private visibility shows as busy to anyone except its owner, delegates and holders of `booking.view.details` there | Booking visibility |

## Records that leave spaceweave

| Path | Authorization |
|---|---|
| Webhooks and the event bus | `webhook.manage`, at organisation scope. Payloads carry ids and the minimum fields; subscribers fetch details through the API under their own credential |
| Exports to Fabric or BigQuery, and the OData feed | `export.aggregate`; aggregated or pseudonymised. `export.personal` only for subject access |
| Connectors pushing to Exchange, Microsoft Places or vendors | The connector's fixed policy. Configuring it needs `connector.manage` |
| Notifications (Teams, email, push) | Sent only to people entitled to see the record: an owner, host, delegate or approver |

## Request flow

![Authorization request flow](diagrams/authorization-request-flow.drawio.svg)

Source: [`diagrams/authorization-request-flow.drawio`](diagrams/authorization-request-flow.drawio)

1. **Authentication** identifies the principal and the channel, and the channel's ceiling is applied.
2. **The handler resolves the target record first.** The check is about this booking, not about the
   route. This is the BOLA defence (threat T5 in the [threat model](threat-model.md)).
3. **`Authorize(ctx, action, resource)` loads:**
   - the principal and its current groups;
   - the role assignments of both;
   - the resource with its ancestors, its owner and its neighbourhoods;
   - any current delegations for `actingFor`.

   It then compiles the assignments, adds the code-owned policies, and calls `cedar.Authorize`.
4. **For bookings, the rules engine runs next,** under the same transaction: hours, closures,
   capacity, quotas, entitlements and approval.
5. **The audit entry** records the decision's reasons, which name the policies and assignments that
   allowed it, in the same transaction as the change.

## List filtering

`Scopes(ctx, action)` returns where the principal may act, from the same sources as `Authorize`. That
covers:
- the place nodes from its assignments, with any kind and audience parts;
- its own records through the member baseline and relationships.

The list query becomes a predicate:
- on the rows' ancestor columns;
- `kind` for an assignment limited to kinds;
- the owner's groups for one limited to an audience;
- `owner = me OR owner IN (people I hold a delegation for)`.

A property test checks that `Authorize` and `Scopes` always agree. Rows that a guardrail touches, such as
private bookings, are re-checked one by one. The options are in
[authorization patterns](authorization-patterns.md#d-list-filtering).

## Administration

- Only organisation administrators create custom roles and make or remove assignments
  ([ADR 0017](../adr/0017-only-organisation-administrators-manage-roles-and-assignments.md)).
- These changes need step-up.
- Nobody can assign a role to themselves, so the separation between Organisation administrator and
  Privacy officer holds.
- The last organisation administrator can't be removed, by any route.
- Built-in roles can't be changed.
- Every change is audited with the before and after.

## API shape

Modelled on Jamf Pro's API roles and privileges, with scope on each grant and stable ids:

| Jamf Pro | spaceweave admin API |
|---|---|
| `GET /v1/api-role-privileges`: a list of strings | `GET /permissions`: `{id, title, description, pillar, grantableAt, stepUp, deprecated}` |
| `/v1/api-roles`: `{id, displayName, privileges[]}` | `/roles`: `{id, name, description, permissions[], builtIn, version}` |
| Account `privilegeLevel`, `accessLevel` and a single `siteId` | `/role-assignments`: `{id, principal{type, id}, roleId, scope{where{type, id}, kinds[], labels[], audience}, source, expiresAt}` |
| API integrations hold roles in a separate model | API clients receive role assignments like people, bounded by their scopes |
| none | `GET /principals/{type}/{id}/effective-permissions?at=`: what someone can do somewhere, and which grant gives it |
| none | `POST /authorization/check` `{principal, action, resource, actingFor?, channel?}` → `{decision, reasons[]}` |
| none | `GET /me/permissions?at=`: what the signed-in person can do, so every client shows only what it may |

## Operations

- **Versions:**
  - cedar-go is pinned at v1.9.4, the current release, and updated by Dependabot.
  - The code-owned policies ship in the binary, so they change only with a release.
- **Validation:** CI validates every embedded policy, and samples of compiled ones, against the Cedar
  schema generated from the catalogue. It uses cedar-go's experimental validator, in tests only.
- **Not used:** policy templates aren't in cedar-go, and `x/exp/batch` is experimental.
- **Cost:** each check makes a handful of indexed reads, reused within the request. A per-person cache
  keyed by an assignment version can be added if profiling shows it is needed.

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
  the [API role](https://developer.jamf.com/jamf-pro/reference/getoneapirole) and
  [privilege](https://developer.jamf.com/jamf-pro/reference/get_v1-api-role-privileges) reference;
  [Go SDK](https://github.com/deploymenttheory/go-sdk-jamfpro-v2)
- [OWASP API1:2023 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/)
