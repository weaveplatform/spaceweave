# 0015: Scope role assignments by place, kind and audience, cascading down the place tree

Status: Proposed

The options are played back, with diagrams, in
[authorization patterns](../architecture/authorization-patterns.md#b-scope-shape).

## Problem statement

The people spaceweave has to serve don't administer the estate along one axis:
- a facilities team runs a venue;
- a parking team runs every car park, in every venue;
- a captain looks after one neighbourhood;
- an approver handles request-only rooms;
- a team lead manages their own team's bookings wherever those people sit.

If an assignment can only name a place, most of these people get either too much or nothing. The scope
of an assignment decides what the estate can express, what each request loads, and how hard the admin
UI is to use.

## Context

- **The place tree:** Organisation → Venue → Building → Level → Space (spaces nest) →
  BookableResource. Settings inherit down that one path
  ([domain model](../research/market/domain-model.md#places--floor-plans),
  [ADR 0011](0011-model-bookable-kinds-as-capability-compositions.md)).
- **A `Neighbourhood`** is a dated set of desks and rooms in one building, and Envoy-style captains
  look after one.
- **A `Selector`** already picks resources by scope, kind and labels for rules, booking modes,
  waitlists and reports ([domain model](../research/market/domain-model.md#space-rules--availability)).
- **Records that belong to people:** bookings, intents, placements, waitlist entries and visits
  have an owner, host or beneficiary. Groups come from Entra (org teams, nested) or from spaceweave
  (delivery teams, dated).
- **The domain model's `Membership`** is "scoped to the organisation, a venue, building, level or group".
- **Jamf Pro** attaches one site to the account, and documents no nesting
  ([accounts](https://developer.jamf.com/jamf-pro/reference/get_v1-accounts-id),
  [sites](https://learn.jamf.com/r/en-US/jamf-pro-documentation-current/Sites)).
- **Cedar's `in`** is transitive over entity parents, and an entity can have several parents
  ([operators](https://docs.cedarpolicy.com/policies/syntax-operators.html),
  [entities](https://docs.cedarpolicy.com/policies/syntax-entity.html)).

## Options

### Option B1: Place only, down to level

**Cons**
- No captains of a neighbourhood or zone, no parking team across venues, no team leads.

### Option B2: Place, down to space and neighbourhood

**Pros**
- Captains, attendants and room owners.

**Cons**
- Still no kind-wide or team-wide roles.

### Option B3: B2 plus kinds and labels

**Pros**
- Parking, event-space and EV teams.
- The same vocabulary as rules.

**Cons**
- Still no team leads.

### Option B4: B3 plus an audience group

**Pros**
- Team leads and HR partners get roles over their people's bookings, intents and placements.

**Cons**
- Two axes, where and whose, to show in the admin UI.

### Option B5: B4 plus collections of places

**Pros**
- Regional teams over venues the tree doesn't group.

**Cons**
- Several paths to the same desk.
- No current need.

## Recommendation

B4, with a scope type that leaves room for collections (B5) later.

## Decision

Proposed, to be confirmed:
- **Every assignment's scope has one required part and two optional ones:**
  - **where** (required): a node of the place tree, meaning the organisation, a venue, building, level,
    space or neighbourhood, with everything beneath it;
  - **what** (optional): kinds and labels, in the `Selector` vocabulary;
  - **whose** (optional): an audience group. It limits the grant to records owned by, hosted by, or for
    the group's current members.
- **Where cascades through Cedar's `in`** over place parents. A neighbourhood is an extra parent of
  its current members.
- **An audience limits only records that belong to people.** A permission over place configuration in
  an audience-limited assignment has no effect, and the admin UI warns about it.
- **Effective permissions are the union** of a principal's own and its current groups' assignments.
  There is no deny and no narrowing lower down.
- **Deleting a place** removes the assignments scoped to it, with an audit entry.
- **A space that a floor-plan revision moves or merges** carries its assignments through the revision
  mapping. A space it removes ends them, as a review item.

## Consequences

- Each request loads the resource's ancestors, its neighbourhoods and its owner's groups.
- Lists filter by place ancestors, kind and owner's groups.
- The role-assignment API and admin UI need where, what and whose pickers.

## Constraints

- Space-level scope depends on stable space keys across revisions
  ([floor-plan pipeline](../architecture/floor-plan-pipeline.md)).

## Verification

Planned:
- Tests for each part of a scope against records beneath, beside and outside it.
- The `Authorize` and `Scopes` agreement test from
  [0013](0013-decide-authorization-with-cedar-behind-one-authorizer.md).

## References

- [Authorization](../architecture/authorization.md#role-assignments) and its
  [scope shape playback](../architecture/authorization-patterns.md#b-scope-shape)
- [Cedar: resources as containers](https://docs.cedarpolicy.com/bestpractices/bp-resources-containers.html)
