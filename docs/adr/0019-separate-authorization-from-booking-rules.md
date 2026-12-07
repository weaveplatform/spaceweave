# 0019: Decide authorization before, and separately from, the booking rules engine

Status: Proposed

The options are played back in
[authorization patterns](../architecture/authorization-patterns.md#e-authorization-and-business-rules).

## Problem statement

spaceweave has two kinds of "may I?":
- who may act on a record, which is authorization;
- whether this booking is allowed now, under the organisation's rules: quotas, hours, closures,
  capacity, entitlements and approval.

Mixing them either forces counting and precedence into the policy engine, or lets the rules engine
decide who people are. Either way, the same booking could be allowed on the web and refused by an
assistant or a calendar sync.

## Context

- **Rules in the domain model:** ordered `Rule`s (allow, deny, limit, require approval) target
  selectors. `Quota` counts per period; `Entitlement` (audience to targets) sets the booking horizon and
  priority; `OperatingHours`, `Closure` and `CapacityLimit` bound availability. They apply to
  allocation, booking and check-in, and the model asks for them to be evaluated in one place
  ([domain model](../research/market/domain-model.md#design-recommendations-for-spaceweave)).
- **Calendar and panel bookings** arrive through sync, and rules are re-applied when they are reconciled
  (threat T10 in the [threat model](../architecture/threat-model.md)).
- **Cedar** has no ordering between policies other than forbid-wins, and no aggregation
  ([authorization](https://docs.cedarpolicy.com/auth/authorization.html)).

## Options

### Option E1: Everything in Cedar

**Cons**
- No precedence or counting.
- Admin-written rules would be Cedar.

### Option E2: Authorization first, then the rules engine

**Pros**
- Each engine does what it is built for.

**Cons**
- Two explanations to present.

### Option E3: Compile rules into Cedar

**Cons**
- Precedence and quotas don't translate.

## Recommendation

E2.

## Decision

Proposed, to be confirmed:
- **The order:** every booking, check-in and allocation command runs the channel ceiling, then
  authorization (Cedar), then the rules engine, in one transaction.
- **Every path runs it the same way:** the web app, Teams, Outlook, the assistant, the API, calendar
  reconciliation and allocation runs.
- **Authorization never counts and never reads hours or closures.** The rules engine never decides who
  administers what.
- **Where they meet:** an `Entitlement` audience or an `Approval` approver may name a role. The rules
  engine asks the authorizer's `Scopes` whether a person holds that role's permission at the target.
- **A refusal says which layer refused:** `403` with the authorization reasons, or `409` or `422` with
  the rule that applied.

## Consequences

- One booking pipeline shared by every channel.
- The rules engine needs its own decision record, out of scope here.

## Verification

Planned:
- Contract tests that run the same booking through every channel and expect the same outcome.

## References

- [Authorization: three layers](../architecture/authorization.md#three-layers-in-order)
