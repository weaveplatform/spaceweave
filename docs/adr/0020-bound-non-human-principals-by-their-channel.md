# 0020: Bound scripts, devices, connectors and jobs by their channel, with fixed policies where roles don't fit

Status: Proposed

The options are played back in
[authorization patterns](../architecture/authorization-patterns.md#f-non-human-principals).

## Problem statement

Much of the traffic into spaceweave doesn't come from a person:
- scripts, Terraform and workflow tools;
- spaceweave's kiosks and room displays;
- Entra SCIM pushes, calendar sync, the HR feed and sensor webhooks;
- spaceweave's own worker and solver jobs.

Each needs exactly the reach its job requires. Treating them all as role holders leaves assignments to
forget. Exempting them from authorization makes a compromised connector an administrator.

## Context

- **Identity:** scripts use Entra client credentials and are "limited by app role" per office.
  Kiosks use device credentials issued by spaceweave, for status and check-in only. Provider callbacks
  are checked by their own protocol ([identity](../architecture/identity.md#callers)).
- **The domain model:** `ApiClient` has an owner, scopes (venue or organisation) and a rate-limit tier.
  `Device` is installed in a `Space`, and `Connector` has a kind and a direction
  ([domain model](../research/market/domain-model.md#integration)).
- **The threat model:** T7 (scripts grabbing scarce space), T10 (booking around rules through a panel),
  T14 (least-privilege workload identity) ([threat model](../architecture/threat-model.md)).

## Options

### Option F1: Roles for every principal

**Cons**
- Every kiosk and connector becomes an assignment to manage, and to get wrong.

### Option F2: Fixed policies for devices, connectors and jobs; bounded roles for API clients

**Pros**
- The reach of system principals is reviewed in code.
- Scripts are as configurable as people, within a ceiling.

**Cons**
- Two mechanisms to explain.

### Option F3: Trust system principals

**Cons**
- Ruled out: no defence in depth.

## Recommendation

F2.

## Decision

Proposed, to be confirmed:
- **`ApiClient`**
  - It receives role assignments like a person.
  - Its client scopes (venue or organisation) and its Entra app roles are a ceiling: a `forbid` refuses
    anything outside them.
  - It never holds `role.*`, `person.view` or `export.personal`.
  - Rate limits apply per client tier.
- **`Device`:** a fixed policy allows status reads and check-in for resources in the device's own
  `Space`. Moving or retiring the device moves or ends that reach.
- **`Connector`:** a fixed policy per kind.
  - Calendar sync may create and update `source: calendar` bookings on calendar-backed resources, and
    read the delegations it feeds.
  - SCIM may manage people and groups.
  - Sensors may write `OccupancySignal`s for their own devices.
  - Every write still passes the rules engine
    ([0019](0019-separate-authorization-from-booking-rules.md)).
- **`Job`:** a fixed policy per job type.
  - A run started by an admin records that admin as the initiator.
  - Publishing an allocation plan needs the initiating admin's permission and step-up.
- **The assistant** is not a principal: it acts as the person, with no step-up actions and no `role.*`.

## Consequences

- Adding a connector kind or job type means adding its fixed policy, reviewed with the code.

## Verification

Planned:
- Tests that each fixed principal is refused one step outside its reach.

## References

- [Authorization: who acts](../architecture/authorization.md#who-acts)
