# Authorization patterns

A playback of the ways spaceweave could implement scoped roles with Cedar, so the choices can be compared
side by side before they are settled. It covers three questions:
- **A. Cedar modelling:** how roles and assignments become a Cedar decision
  ([ADR 0016](../adr/0016-compile-role-assignments-into-cedar-policies-per-request.md)).
- **B. Scope depth:** where a role can be assigned in the place hierarchy
  ([ADR 0015](../adr/0015-grant-roles-at-a-scope-that-cascades-down-the-place-hierarchy.md)).
- **C. List filtering:** how "what can I see?" is answered.

The design they plug into is [authorization](authorization.md).

## One scenario for every pattern

| | |
|---|---|
| **Places** | Organisation Acme. London site with building B1 and levels L1 to L3. Manchester site with building M1 and level G |
| **Roles** | **Site administrator** (`place.manage`, `floorplan.publish`, `booking.manage`, …). **Booking administrator** (`booking.manage`, `booking.approve`, `checkin.override`) |
| **People** | Priya is in the Entra group **Facilities London**. Sam is not in it |
| **Assignments** | a-91: Facilities London holds Site administrator at the London site. a-92: Priya holds Booking administrator at building M1 |
| **Questions** | 1. May Priya publish the plan for London L3? (yes, through a-91) 2. May Priya cancel someone's booking on Manchester G? (yes, through a-92) 3. May Priya publish a plan for Manchester G? (no) 4. May Sam do any of these? (no) |

## A. Cedar modelling

![Cedar modelling patterns](diagrams/authorization-cedar-patterns.drawio.svg)

Source: [`diagrams/authorization-cedar-patterns.drawio`](diagrams/authorization-cedar-patterns.drawio)

cedar-go does not support policy templates. Its README lists them among what it doesn't yet include,
and since v1.9.0 template links are refused
([README](https://github.com/cedar-policy/cedar-go#comparison-to-the-rust-implementation),
[v1.9.0](https://github.com/cedar-policy/cedar-go/releases/tag/v1.9.0)). Templates are Cedar's own
answer to scoped roles, so every pattern below either stands in for them or avoids them.

### A1. Compile each assignment into a policy (recommended)

**Stored in SQL:**
- roles and their permissions;
- assignments: principal, role and scope.

**For each request:**
- load the assignments of the principal and of its groups;
- write one policy per assignment;
- add the guardrails.

```cedar
@assignment("a-91") @role("site-administrator")
permit (principal in Group::"facilities-london",
        action in [Action::"place.manage", Action::"floorplan.publish", Action::"booking.manage"],
        resource in Site::"london");

@assignment("a-92") @role("booking-administrator")
permit (principal == User::"priya",
        action in [Action::"booking.manage", Action::"booking.approve", Action::"checkin.override"],
        resource in Building::"m1");
```

**Entities for question 1:**
- `User::"priya"`, with parent `Group::"facilities-london"`;
- `FloorPlan` → `Level::"l3"` → `Building::"b1"` → `Site::"london"` → `Organisation::"acme"`.

**Decision:** allow. The reasons are `[a-91]`.

- **Pros**
  - Uses only stable cedar-go features.
  - Each policy reads like Cedar's template-linked policy.
  - The reasons name the exact assignment.
  - A role or assignment change applies on the next request, with nothing to sync.
- **Cons**
  - The policy set is built per principal, at a cost of one policy per assignment that person holds.
- **Upgrade path:** if cedar-go adds templates, this becomes one template per role plus one link per
  assignment, with the same meaning.

### A2. One policy per role, scopes in entity tags

**Stored in SQL:** the same as A1.

**For each request:**
- merge the scopes of the principal's own assignments and its groups' into tags on the principal, one
  tag per role;
- the policy set has one policy per role.

```cedar
@role("site-administrator")
permit (principal,
        action in [Action::"place.manage", Action::"floorplan.publish", Action::"booking.manage"],
        resource)
when { principal.hasTag("site-administrator") &&
       resource in principal.getTag("site-administrator") };
```

Priya's entity carries these tags:

```json
"tags": {
  "site-administrator":    [{"__entity": {"type": "Site",     "id": "london"}}],
  "booking-administrator": [{"__entity": {"type": "Building", "id": "m1"}}]
}
```

**Decision:** allow. The reason is the role policy, not the assignment.

- **Pros**
  - The policy set changes only when a role changes, so it can be built once and shared.
- **Cons**
  - Group grants are merged in Go before Cedar sees them, so part of the logic is outside Cedar.
  - The audit can't say which assignment allowed the request without a second lookup.
  - The conditions are harder to read and review.

### A3. Roles as groups, one per role and place

**Stored in SQL:** the same.

**For each request:**
- each assignment becomes a parent of the principal, such as `RoleAt::"site-administrator@london"`;
- a policy per role-and-place group carries the scope.

```cedar
permit (principal in RoleAt::"site-administrator@london",
        action in [Action::"place.manage", Action::"floorplan.publish", Action::"booking.manage"],
        resource in Site::"london");
```

- **Pros**
  - This is Cedar's first documented pattern
    ([roles with groups](https://docs.cedarpolicy.com/bestpractices/bp-implementing-roles-groups.html)).
- **Cons**
  - Roles × places groups, each still needing its own policy to carry the place. That is A1 with an
    extra entity in the middle.

### A4. Native templates

```cedar
@role("site-administrator")
permit (principal in ?principal,
        action in [Action::"place.manage", Action::"floorplan.publish", Action::"booking.manage"],
        resource in ?resource);
// link a-91: ?principal = Group::"facilities-london", ?resource = Site::"london"
```

Not possible with cedar-go today. This is the shape A1 grows into.

### A5. Role checks in Go, Cedar for guardrails only

**What happens:**
- Go walks the assignments and the place ancestors, and decides the grant itself.
- Cedar runs only the forbid guardrails, with a single `permit (principal, action, resource)` beneath
  them.

- **Pros**
  - The simplest Cedar use.
- **Cons**
  - Two engines decide.
  - The cascade and explanations are hand-written.
  - Cedar adds little.

### Comparison

| | A1 compiled | A2 tags | A3 role groups | A4 templates | A5 Go + guardrails |
|---|---|---|---|---|---|
| Works with cedar-go today | yes | yes | yes | **no** | yes |
| Whole decision inside Cedar | yes | partly (group merge in Go) | yes | yes | no |
| Reasons name the assignment | **yes** | no, the role | no, the group | yes | hand-built |
| Policies per request | assignments the principal holds | number of roles | role-and-place groups held | links held | 1 plus guardrails |
| Policy set shareable across users | no | **yes** | no | yes | yes |
| Readability for reviewers | high | medium | medium | high | n/a |
| **Recommendation** | **chosen** | fallback if per-user cost matters | no | when cedar-go adds templates | no |

## B. Scope depth

![Scope depth](diagrams/authorization-cascade.drawio.svg)

Source: [`diagrams/authorization-cascade.drawio`](diagrams/authorization-cascade.drawio)

Wherever a role is assigned, it cascades down through Cedar's `in`. The options differ in where an
assignment can attach.

### B1. Organisation, Site, Building, Level (recommended now)

- **Example:** Facilities London at the London site; a captain for London L3.
- **Entities per request:** the resource and at most four ancestors.
- **Lists:** filter on the `site_id`, `building_id` and `level_id` columns every place-bound row
  already carries.
- **Admin UI:** a four-level tree picker.
- **Risk:** a zone captain gets the whole level.

### B2. B1 plus Space

- **Example:** a captain for the "Quiet zone" on L3; an attendant for the B1 car park.
- **Entities per request:** a longer chain, because spaces nest.
- **Lists:** add a `space_path` column, or a closure table for spaces.
- **Admin UI:** the tree gains space nodes from the published floor plan.
- **Risk:** a new floor-plan revision can move or remove a space. Assignments must follow the
  revision's space mapping
  ([floor-plan pipeline](floor-plan-pipeline.md)), or they are lost.

### B3. B2 plus Group as an audience

- **Example:** a team lead manages the bookings of the people in their team, wherever they sit.
- **Entities per request:** the resource's owner and that owner's groups, as well as the place chain.
- **Lists:** a join from bookings to their owners' groups.
- **Admin UI:** a second picker for whom the role covers, as well as where.
- **Risk:** two axes per grant are hard to explain, and the case overlaps with `Delegation` and booking
  rules.

### B4. B1 plus Collections

- **Example:** a "London estate" collection holds the London site and a satellite office in another
  site's tree. One assignment covers both.
- **Entities per request:** the place chain plus each place's collections, as extra parents. Cedar
  allows several parents per entity.
- **Lists:** the collections expand to their places when filtering.
- **Admin UI:** a collection editor and a picker that shows collections next to the tree.
- **Risk:** more than one path to the same desk, so "why can they?" needs the reasons from the decision.

### Comparison

| | B1 | B2 | B3 | B4 |
|---|---|---|---|---|
| Meets the stated requirement (site to building to level) | yes | yes | yes | yes |
| Zone or car-park captains | no | **yes** | yes | no |
| Grants over a team's people | no | no | **yes** | no |
| Groupings that cross the tree | no | no | no | **yes** |
| Ancestors loaded per check | at most 4 | 4 plus space depth | place chain plus owner's groups | place chain plus collections |
| Depends on floor-plan revision mapping | no | **yes** | yes | no |
| **Recommendation** | **now** | next, once space keys are stable | not yet, use Delegation | when a customer has a cross-site estate |

B2 and B4 add to B1 without changing stored assignments: each just allows another scope type.

## C. List filtering

Cedar decides one request at a time, so it can't directly answer "every booking I may see".

| Option | How | Pros | Cons |
|---|---|---|---|
| **C1. Scopes from assignments (recommended)** | `Scopes(ctx, action)` returns the places where the principal holds the action, and the list query filters on ancestor columns | One indexed query; uses the same assignments as `Authorize` | Guardrails that depend on an object's own attributes need a per-row re-check; needs a test that the two paths agree |
| C2. cedar-go batch evaluation | `x/exp/batch` partially evaluates the policies with the resource as a variable | Cedar answers it | Experimental, with no compatibility guarantee ([batch](https://pkg.go.dev/github.com/cedar-policy/cedar-go/x/exp/batch)) |
| C3. Check every candidate | Load the rows, then call `Authorize` for each one | Always right | Cost grows with the size of the estate; paging breaks |

The test that keeps C1 honest is a property test: it generates a place tree, roles and assignments,
then for every principal, action and place checks that `Authorize` allows the place exactly when
`Scopes` covers it.

## The request flow

![Authorization request flow](diagrams/authorization-request-flow.drawio.svg)

Source: [`diagrams/authorization-request-flow.drawio`](diagrams/authorization-request-flow.drawio)

## Sources

- [cedar-go](https://github.com/cedar-policy/cedar-go), its
  [releases](https://github.com/cedar-policy/cedar-go/releases) and
  [package documentation](https://pkg.go.dev/github.com/cedar-policy/cedar-go)
- Cedar:
  [implementing roles](https://docs.cedarpolicy.com/bestpractices/bp-implementing-roles.html);
  [roles with groups](https://docs.cedarpolicy.com/bestpractices/bp-implementing-roles-groups.html);
  [roles with templates](https://docs.cedarpolicy.com/bestpractices/bp-implementing-roles-templates.html);
  [roles with attributes](https://docs.cedarpolicy.com/bestpractices/bp-implementing-roles-attributes.html);
  [entities](https://docs.cedarpolicy.com/policies/syntax-entity.html);
  [operators](https://docs.cedarpolicy.com/policies/syntax-operators.html)
- [Jamf Pro sites](https://learn.jamf.com/r/en-US/jamf-pro-documentation-current/Sites)
