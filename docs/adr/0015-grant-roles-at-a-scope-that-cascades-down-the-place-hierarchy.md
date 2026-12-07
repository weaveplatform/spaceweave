# 0015: Grant roles to people and groups at a scope that cascades down the place hierarchy

Status: Proposed

The scope depth is still open. The four options are played back, with diagrams, in
[authorization patterns](../architecture/authorization-patterns.md#b-scope-depth). The
recommendation below is a proposal until it is accepted.

## Problem statement

A facilities manager for London should manage London's buildings and levels without being able to touch
Manchester. Granting that once, at the London site, and having it reach every building, level, plan,
space and desk beneath it, is the core of the requirement. Where grants can attach decides what the
estate can express, how much each request has to load, and how hard the admin UI is to use.

## Context

- **The place hierarchy:** Organisation → Site (Venue) → Building → Level → Space → BookableResource,
  with settings already inheriting down that one path
  ([domain model](../research/market/domain-model.md#places--floor-plans),
  [ADR 0011](0011-model-bookable-kinds-as-capability-compositions.md)).
- **The domain model's role entity** is "scoped to the organisation, a venue, building, level or group".
- **Jamf Pro** attaches one site to the *account*, not to each grant, and its documentation describes no
  nesting of sites. Someone who administers one site and only views another can't be expressed with
  one account ([accounts](https://developer.jamf.com/jamf-pro/reference/get_v1-accounts-id),
  [sites](https://learn.jamf.com/r/en-US/jamf-pro-documentation-current/Sites)).
- **Cedar's `in`** is transitive over entity parents, so `resource in Site::"london"` holds for a desk
  whose parent chain reaches London
  ([operators](https://docs.cedarpolicy.com/policies/syntax-operators.html)). An entity may have several
  parents ([entities](https://docs.cedarpolicy.com/policies/syntax-entity.html)).

## Options

Each option is the previous one plus more. Everything granted cascades down.

### Option B1: Organisation, Site, Building, Level

**Pros**
- Covers the stated requirement; scope picker is a four-level tree.
- Smallest entity load per request: at most four ancestors.

**Cons**
- A captain for one zone of a floor gets the whole floor.

### Option B2: B1 plus Space

**Pros**
- Zone captains, a car park attendant, a team room owner.

**Cons**
- Spaces nest, so ancestor chains are longer and change when a new floor-plan revision moves a space.

### Option B3: B2 plus Group as an audience scope

A grant over a group's *people* rather than over places: "manage bookings for my team".

**Pros**
- Matches the domain model's "or group" scope and team leads booking for their team.

**Cons**
- A second axis: a request now needs both a place and a person check, and the UI needs both pickers.
- Overlaps with `Delegation`, which already covers booking for a named person.

### Option B4: B1 plus Collections

Administrator-defined sets of sites or buildings ("London estate", "Labs"), added as extra parents.

**Pros**
- Jamf-style arbitrary groupings over the physical tree, at no cost to the cascade.

**Cons**
- A place can sit in several collections, so "who can reach this desk?" has several paths to explain.

## Recommendation

B1 now, designed so that B2 and B4 add without changing stored assignments. Group as an audience
(B3) is better served by `Delegation` and booking rules until a real case needs it.

## Decision

Proposed, to be confirmed:
- **An assignment** is (principal, role, scope), plus where it came from and an optional expiry:
  - principal: a user, a group or an application;
  - scope: the organisation, a site, a building or a level (B1);
  - source: `direct`, or `group-mapping` when it came from a mapped Entra group.
- **Scope cascades down** through Cedar's `in` over place parents. It covers places created after the
  grant, with nothing to copy.
- **Effective permissions are the union** of a principal's own and its groups' assignments. There is no
  deny and no narrowing lower down.
- **A role's permissions apply only where they can.** An organisation-only permission in a role granted
  at a site has no effect there; the admin UI warns about it.
- **Deleting a place** removes the assignments scoped to it, recorded in the audit log.
- **Moving** a building to another site moves its grants with it, because grants follow parents.

## Consequences

- Each request loads the resource's ancestor chain; places need an ancestors lookup in the database.
- Lists filter by the scopes where the principal holds the action, not by checking each row.

## Constraints

- Space-level scope (B2) depends on how floor-plan revisions keep space keys stable
  ([floor-plan pipeline](../architecture/floor-plan-pipeline.md)).

## Verification

Planned:
- Tests of grants at each scope against resources at each depth beneath and beside it.
- The `Authorize` and `Scopes` agreement test from [0013](0013-decide-authorization-with-cedar-behind-one-authorizer.md).

## References

- [Authorization patterns: scope depth](../architecture/authorization-patterns.md#b-scope-depth)
- [Cedar: resources as containers](https://docs.cedarpolicy.com/bestpractices/bp-resources-containers.html)
