# Authorization patterns

A playback of the ways spaceweave could implement [authorization](authorization.md). It sets out the
options for each open question side by side, with diagrams and one worked scenario, so the choices can
be made with the whole product in view: booking, allocation, rules, integration and privacy, not only
the place tree.

| | Question | ADR |
|---|---|---|
| [A](#a-cedar-modelling) | How do role assignments become Cedar decisions? | [0016](../adr/0016-compile-role-assignments-into-cedar-policies-per-request.md) |
| [B](#b-scope-shape) | What can a role assignment be scoped to: where, what and whose? | [0015](../adr/0015-scope-role-assignments-by-place-kind-and-audience.md) |
| [C](#c-relationships) | How are ownership, delegation, hosting and approval authorized? | [0018](../adr/0018-authorize-ownership-delegation-and-hosting-with-relationship-policies.md) |
| [D](#d-list-filtering) | How is "what can I see?" answered? | [0013](../adr/0013-decide-authorization-with-cedar-behind-one-authorizer.md) |
| [E](#e-authorization-and-business-rules) | Where does authorization stop and the booking rules engine start? | [0019](../adr/0019-separate-authorization-from-booking-rules.md) |
| [F](#f-non-human-principals) | How are scripts, kiosks, connectors and jobs authorized? | [0020](../adr/0020-bound-non-human-principals-by-their-channel.md) |

## One scenario for every pattern

| | |
|---|---|
| **Places** | Organisation Acme. London venue: building B1 with levels L1 to L3, a car park space with EV and standard bays, and the Trading neighbourhood on L3. Manchester venue: building M1, level G |
| **Groups** | Facilities London (Entra org team). Car parks (Entra). Sales (Entra), with Priya's team as a nested group. Project Atlas (a delivery team, until 31 March) |
| **Assignments** | a-91: Facilities London holds Workplace administrator at London. a-140: Car parks holds Booking administrator at the organisation, for `parking_bay`. a-150: Raj holds Captain at the Trading neighbourhood. a-160: Mia (Sales lead) holds Booking administrator at the organisation, for the audience Sales |
| **Relationships** | Sam has a "book for" delegation from Priya until 30 June. Priya hosts a visit from a guest on Friday |
| **Non-human** | A kiosk installed in the L3 kitchen space. The calendar-sync connector. A Terraform client scoped to London |
| **Questions** | 1. May Facilities London publish the L3 plan? 2. May Car parks cancel a booking for an EV bay in Manchester? 3. May Raj check someone in at a Trading desk, or at an L1 desk? 4. May Mia move a Sales person's booking in Manchester? 5. May Sam book a desk for Priya, and for Kim? 6. May the kiosk cancel a booking? 7. May anyone read Priya's badge-ins? |

The answers are 1 yes, 2 yes, 3 yes then no, 4 yes, 5 yes then no, 6 no, and 7 no. Each answer is
reached in a different way in each pattern below.

## A. Cedar modelling

![Cedar modelling patterns](diagrams/authorization-cedar-patterns.drawio.svg)

Source: [`diagrams/authorization-cedar-patterns.drawio`](diagrams/authorization-cedar-patterns.drawio)

cedar-go does not support policy templates. Its README lists them among what it doesn't yet include, and
since v1.9.0 template links are refused
([README](https://github.com/cedar-policy/cedar-go#comparison-to-the-rust-implementation),
[v1.9.0](https://github.com/cedar-policy/cedar-go/releases/tag/v1.9.0)). Templates are Cedar's own
answer to scoped roles, so every pattern below either stands in for them or avoids them.

### A1. Compile each assignment into a policy (recommended)

SQL holds roles and assignments. Each request loads the assignments of the principal and its groups,
and writes one policy per assignment. A scope's kind and audience parts become `when` conditions, so
every part of the scope ([B](#b-scope-shape)) stays inside Cedar.

```cedar
@assignment("a-140") @role("booking-administrator")
permit (principal in Group::"car-parks",
        action in [Action::"booking.view.details", Action::"booking.manage", Action::"checkin.override"],
        resource in Organisation::"acme")
when { resource.kind == "parking_bay" };

@assignment("a-160") @role("booking-administrator")
permit (principal == Person::"mia",
        action in [Action::"booking.view.details", Action::"booking.manage", Action::"checkin.override"],
        resource in Organisation::"acme")
when { resource.owner in Group::"sales" };
```

- **Pros**
  - Uses only stable cedar-go features.
  - Each policy reads like a template-linked policy.
  - The reasons name the exact assignment.
  - A change applies on the next request, with nothing to sync.
  - Kind and audience limits are just more conditions.
- **Cons**
  - The policy set is built per principal.
- **Upgrade path:** to native templates, if cedar-go adds them.

### A2. One policy per role, scopes in entity tags

One policy per role reads the principal's scopes from tags, `resource in principal.getTag("role")`.

- **Pros**
  - The policy set changes only when a role changes.
- **Cons**
  - Kind and audience limits don't fit in a tag, so they need a policy per role and limit combination.
  - Group grants are merged in Go before Cedar sees them.
  - The reasons name the role, not the assignment.

### A3. Roles as groups, one per role and scope

The principal is placed `in RoleAt::"booking-administrator@acme/parking_bay"`, with a policy per group.

- **Cons**
  - The number of groups grows as roles × places × kinds × audiences.

### A4. Native templates

The future shape of A1. Not possible with cedar-go today.

### A5. Role checks in Go, Cedar only for guardrails

- **Cons**
  - Two engines decide, and the kind, audience and place logic is hand-written.

| | A1 compiled | A2 tags | A3 role groups | A4 templates | A5 Go + guardrails |
|---|---|---|---|---|---|
| Works with cedar-go today | yes | yes | yes | **no** | yes |
| Kind and audience limits | conditions | a policy per combination | a group per combination | conditions | Go |
| Whole decision inside Cedar | yes | partly | yes | yes | no |
| Reasons name the assignment | **yes** | no | no | yes | hand-built |
| **Recommendation** | **chosen** | no | no | when cedar-go adds templates | no |

## B. Scope shape

![Scope shape](diagrams/authorization-cascade.drawio.svg)

Source: [`diagrams/authorization-cascade.drawio`](diagrams/authorization-cascade.drawio)

A role assignment is scoped along up to three dimensions. Each option adds to the one before.

| Option | Where | What | Whose | Who it serves in the roadmap |
|---|---|---|---|---|
| **B1** | Organisation, venue, building, level | none | none | Workplace and floor-plan administrators |
| **B2** | B1 plus space and neighbourhood | none | none | Captains of a neighbourhood or zone; a car park attendant; a room owner; a kiosk's space |
| **B3** | B2 | kinds and labels, the `Selector` language | none | Parking teams across venues; event-space coordinators; EV bay managers; approvers for request-only rooms |
| **B4 (recommended)** | B2 | kinds and labels | an audience group | Team leads and assistants managing their team's bookings and intents; HR business partners for a department's allocation |
| **B5** | B4 plus collections | kinds and labels | an audience group | Regional estates teams over venues that the tree doesn't group |

**Notes on each part:**
- **Where** follows the place tree with Cedar's `in`:
  - space-level grants follow the floor-plan revision's mapping when spaces move
    ([floor-plan pipeline](floor-plan-pipeline.md));
  - a neighbourhood is an extra parent of its current members, so a captain's reach follows the
    neighbourhood's dated membership.
- **What** reuses the `Selector` vocabulary, so a role scoped to "EV bays at HQ" means exactly what a rule
  scoped to "EV bays at HQ" means.
- **Whose** applies only to records that belong to people: bookings, intents, placements, waitlist
  entries and visits. Place configuration has no owner, so an audience-limited role can't change it.
  The admin UI warns when a role holds such permissions.
- **Collections** (B5) can be added later as extra parents without changing stored assignments.

**Recommendation:** B4 now, with a scope type that leaves room for B5.

## C. Relationships

![Relationships](diagrams/authorization-relationships.drawio.svg)

Source: [`diagrams/authorization-relationships.drawio`](diagrams/authorization-relationships.drawio)

Much of what people do isn't administration at all. They manage their own bookings, a delegate books for
their manager, a host manages a guest's visit, an approver decides requests routed to them, and a
kiosk records check-ins in its own space. Roles are the wrong tool for these: the grant follows a
relationship between two specific records, and it comes and goes with that relationship.

### C1. Code-owned relationship policies over entity attributes (recommended)

A small fixed set of Cedar policies, shipped with spaceweave, covers every relationship. The authorizer
fills in the attributes they read: the booking's `owner`, the visit's `host`, the delegations the
principal currently holds, and the device's `space`.

```cedar
@id("owner")
permit (principal, action in Action::"member.ownRecords", resource)
when { resource has owner && resource.owner == principal };

@id("delegation-book-for")
permit (principal, action in Action::"booking.createFor", resource)
when { context has actingFor &&
       principal in context.actingFor.delegates.bookFor &&
       resource.owner == context.actingFor };

@id("host")
permit (principal, action in Action::"visit.hostActions", resource is Visit)
when { resource.host == principal };
```

- **Pros**
  - Reviewed once in code, the same for every organisation.
  - The validity dates are applied when the attributes are loaded.
  - The reasons name the relationship ("delegation-book-for").
- **Cons**
  - The authorizer must load the right relationship data for each kind of record.

### C2. Compile each delegation into a permit, like a role assignment

- **Pros**
  - One mechanism for everything.
- **Cons**
  - Delegations from Exchange calendar grants change often, so many short-lived policies.
  - Ownership can't be expressed this way at all.

### C3. Check relationships in Go before calling Cedar

- **Cons**
  - Ownership and delegation are the most common checks, so most decisions would happen outside Cedar.

**Recommendation:** C1.

## D. List filtering

Cedar decides one request at a time, so it can't directly answer "every booking I may see".

| Option | How | Pros | Cons |
|---|---|---|---|
| **D1. Scopes from the same sources (recommended)** | `Scopes(ctx, action)` returns the place nodes, kinds and audiences from assignments, plus "mine" and "people I'm a delegate for". The list query filters on ancestor columns, `kind` and owner | One indexed query | Rows a guardrail touches, such as private bookings, are re-checked one by one; needs a test that the two paths agree |
| D2. cedar-go batch evaluation | `x/exp/batch` partially evaluates the policies with the resource as a variable | Cedar answers it | Experimental, with no compatibility guarantee ([batch](https://pkg.go.dev/github.com/cedar-policy/cedar-go/x/exp/batch)) |
| D3. Check every candidate | Load rows, then call `Authorize` for each | Always right | Cost grows with the estate; paging breaks |

The property test that keeps D1 honest generates places, groups, assignments and delegations. For every
principal, action and record, it checks that `Authorize` allows the record exactly when `Scopes` covers
it.

## E. Authorization and business rules

The domain model already has a rules layer: ordered `Rule`s (allow, deny, limit, require approval)
over selectors, with `Quota`, `Entitlement`, `OperatingHours`, `Closure` and `CapacityLimit`, applied
to allocation, booking and check-in.

| Option | How | Pros | Cons |
|---|---|---|---|
| E1. Everything in Cedar | Rules and quotas become Cedar policies | One engine | Cedar has no ordering, no counting and no "most specific wins"; quotas need counts loaded into context; rules written by admins would be Cedar |
| **E2. Authorization first, then the rules engine (recommended)** | Cedar decides whether the principal may act on the record; the rules engine then decides whether this booking is allowed now | Each engine does what it is built for; rules keep their ordering, limits and explanations | Two explanations to show; the order must be the same in every path: web, assistant, calendar reconciliation and allocation |
| E3. Rules compiled into Cedar | Admin rules are translated into Cedar | One decision | Precedence and quotas don't translate; a second compiler to maintain |

Where they meet:
- an `Entitlement`'s audience, or an `Approval`'s approver, can name a role;
- the rules engine resolves that by asking `Scopes` for the role's permission at the target.

Calendar bookings arriving through sync (threat T10) skip layer 2 under the connector's fixed policy,
but never skip layer 3.

**Recommendation:** E2.

## F. Non-human principals

| Principal | F1. Roles for everyone | **F2. Fixed policies plus bounded roles (recommended)** |
|---|---|---|
| `ApiClient` (scripts, Terraform, workflow tools) | Role assignments | Role assignments, bounded by the client's scopes (venue or organisation) and Entra app roles. It never holds `role.*` or personal-data exports |
| `Device` (kiosks, displays) | A "kiosk" role per device | A fixed policy: status and check-in in its own space. Moving the device moves its reach |
| `Connector` (SCIM, calendar sync, HR, sensors) | A role per connector | A fixed policy per connector kind. Its writes still pass the rules engine |
| `Job` (allocation, release, retention) | A system role | A fixed policy per job type. A run an admin started records that admin; publishing still needs the admin's step-up |

F1 makes every kiosk and connector an administrator's assignment to forget. F2 keeps their reach
fixed in code, where it is reviewed. A third option, letting system principals skip authorization
entirely, is ruled out: it is how a compromised connector becomes an administrator.

**Recommendation:** F2.

## Request flow

![Authorization request flow](diagrams/authorization-request-flow.drawio.svg)

Source: [`diagrams/authorization-request-flow.drawio`](diagrams/authorization-request-flow.drawio)

## Sources

- [cedar-go](https://github.com/cedar-policy/cedar-go), its
  [releases](https://github.com/cedar-policy/cedar-go/releases) and its
  [package documentation](https://pkg.go.dev/github.com/cedar-policy/cedar-go)
- Cedar:
  [implementing roles](https://docs.cedarpolicy.com/bestpractices/bp-implementing-roles.html);
  [roles with groups](https://docs.cedarpolicy.com/bestpractices/bp-implementing-roles-groups.html);
  [roles with templates](https://docs.cedarpolicy.com/bestpractices/bp-implementing-roles-templates.html);
  [roles with attributes](https://docs.cedarpolicy.com/bestpractices/bp-implementing-roles-attributes.html);
  [entities](https://docs.cedarpolicy.com/policies/syntax-entity.html);
  [operators](https://docs.cedarpolicy.com/policies/syntax-operators.html)
- [Jamf Pro sites](https://learn.jamf.com/r/en-US/jamf-pro-documentation-current/Sites)
