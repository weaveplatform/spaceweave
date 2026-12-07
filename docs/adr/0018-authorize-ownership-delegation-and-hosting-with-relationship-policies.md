# 0018: Authorize ownership, delegation, hosting and approval with code-owned relationship policies

Status: Proposed

The options are played back in
[authorization patterns](../architecture/authorization-patterns.md#c-relationships).

## Problem statement

Most of what people do in spaceweave isn't administration:
- they manage their own bookings, intents and vehicles;
- a delegate books for their manager;
- a host manages a guest's visit;
- an approver decides the requests routed to them.

These permissions follow a relationship between two specific records and last only as long as it does.
Modelling them as role assignments would mean one assignment per relationship. Leaving them to each
handler would put the most common checks outside the authorizer.

## Context

- **`Delegation`**: a delegate acts for a principal with a scope of "book for", "manage bookings" or
  "manage allocation". It comes from a calendar delegate grant or is set up in the app, and has
  validity dates. Bookings record both the owner and the acting delegate
  ([domain model](../research/market/domain-model.md#users--rbac)).
- **Exchange delegate grants** feed `Delegation` through calendar sync, so they change outside
  spaceweave ([integration architecture](../architecture/integration-architecture.md)).
- **Other relationships:** `Visit` has a host, and `Approval` names an approver role. A `Booking` has
  an owner, an acting delegate and a beneficiary.
- **Cedar** policies can compare attributes, test set membership, and compare `datetime` values
  ([operators](https://docs.cedarpolicy.com/policies/syntax-operators.html)).

## Options

### Option C1: A fixed set of relationship policies in Cedar

**Pros**
- Reviewed once, the same everywhere.
- The reasons name the relationship.

**Cons**
- The authorizer loads relationship data for each record type.

### Option C2: Compile each delegation into a permit

**Cons**
- Many short-lived policies.
- Can't express ownership.

### Option C3: Check relationships in Go

**Cons**
- The most common decisions would be outside Cedar.

## Recommendation

C1.

## Decision

Proposed, to be confirmed:
- **Every active person has the member baseline:**
  - view places and resources' availability;
  - book for themselves where the rules allow;
  - manage their own bookings, intents, waitlist entries, vehicles and delegations;
  - host visits.
- **Relationship policies are code-owned `.cedar` files:**
  - `owner`: a person acts on records they own or are the beneficiary of;
  - `delegation-*`: a delegate acts for the person who delegated, within the delegation's scope and
    while it is valid (`context.now` between its dates). It covers only that person's records;
  - `host`: a host manages their visits and their guests' bookings;
  - `approver`: a person sees and decides the approvals routed to a role they hold at the resource;
  - `device-space`: a device acts within the space it is installed in
    ([0020](0020-bound-non-human-principals-by-their-channel.md)).
- **Attributes come from the authorizer.** It loads only current delegations and memberships, and fills
  `owner`, `host`, `beneficiary` and the principal's delegations.
- **Acting for someone is explicit.** The request carries `actingFor`, and the audit entry records both
  people.

## Consequences

- Delegations made in Exchange take effect in spaceweave at the next calendar sync.
- Booking APIs take an optional "on behalf of" person.

## Verification

Planned:
- Tests per relationship: inside and outside its dates, for the delegator and for someone else, and for
  each delegation scope.

## References

- [Authorization: where permissions come from](../architecture/authorization.md#where-permissions-come-from)
