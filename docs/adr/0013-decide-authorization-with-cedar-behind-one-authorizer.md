# 0013: Decide authorization with Cedar, through cedar-go, behind one authorizer

Status: Accepted

## Problem statement

Every request to spaceweave has to answer one question: may this person, group member or application
do this action to this object? Booking administrators, floor-plan editors, captains and scripts all act on
places that sit in a hierarchy. If each module answers that question in its own code, the answers drift
apart, nobody can explain why a request was allowed, and broken object-level authorization (OWASP
API1:2023, threat T5 in the [threat model](../architecture/threat-model.md)) becomes likely.

## Context

- **What the domain needs** ([domain model](../research/market/domain-model.md#users--rbac)): a role is
  granted to a person or group, scoped to the organisation, a venue, building, level or group. Grants at
  one place must reach everything beneath it ([ADR 0015](0015-grant-roles-at-a-scope-that-cascades-down-the-place-hierarchy.md)).
- **What identity already promises** ([identity](../architecture/identity.md)): spaceweave checks every
  token and every call itself; admins need step-up through the `acrs` claim for four actions;
  applications are limited by role per office; assistants get exactly the person's permissions.
- **No code exists yet** for authorization, so there is no current approach to keep.
- **Cedar** is a policy language with default deny, `forbid` that overrides `permit`, and a transitive
  `in` operator over entity parents, which expresses a place hierarchy directly
  ([operators](https://docs.cedarpolicy.com/policies/syntax-operators.html),
  [authorization](https://docs.cedarpolicy.com/auth/authorization.html)).
- **cedar-go** v1.9.4 (Apache-2.0, Go 1.26 or later; spaceweave builds on Go 1.27) ships the core
  authorizer, Cedar and JSON policy formats, entity JSON, and every core and extension type. It does
  **not** yet include policy templates, the formatter, partial evaluation or the CLI; schema validation
  and batch evaluation are experimental under `x/exp`
  ([README](https://github.com/cedar-policy/cedar-go#comparison-to-the-rust-implementation),
  [releases](https://github.com/cedar-policy/cedar-go/releases)).

## Options

### Option A: Role checks written in Go

Each handler checks a capability string against the principal's roles, with scope logic written by
hand.

**Pros**
- No dependency; simplest to start.

**Cons**
- The cascade, guardrails and explanations are reimplemented by hand in every module that needs them.
- Rules live in code paths, not in one reviewable place; "why was this allowed?" has no answer.

### Option B: Cedar, in process, through cedar-go

A single `Authorizer` builds a Cedar request from the principal, action and resource, supplies the
entities involved, and evaluates a policy set.

**Pros**
- Default deny and forbid-wins are properties of the engine, not of each handler.
- `in` over entity parents gives the place cascade with no extra code.
- The decision's diagnostics name the policies that decided, so every allow can be explained and audited.
- In process: no network hop and no extra service to run in each UK region.
- Policies are text, reviewed in pull requests like code.

**Cons**
- cedar-go has no policy templates, so per-assignment policies need another shape
  ([ADR 0016](0016-compile-role-assignments-into-cedar-policies-per-request.md)).
- Cedar answers yes or no for one request; listing what someone may see needs a separate path.
- Schema validation in Go is experimental.

### Option C: Open Policy Agent and Rego

**Pros**
- Mature and widely deployed; partial evaluation for list filtering.

**Cons**
- Rego is a general query language: harder to review and to prove properties of than Cedar.
- Usually run as a sidecar or a separate service.

### Option D: A relationship-based service (OpenFGA or another Zanzibar-style system)

**Pros**
- Hierarchies and "list objects" are native.

**Cons**
- Another stateful service to run, back up and keep in step with spaceweave's database.
- Role definitions, guardrails and step-up conditions fit it less naturally than relationships.

## Recommendation

Option B. It was the requested direction, and it is the best fit: the place hierarchy maps onto Cedar's
entity parents, the engine runs in process, and each decision can be explained. The trade-off accepted is
building two things cedar-go lacks: a stand-in for templates, and list filtering.

## Decision

- **One authorizer.** The identity module owns an `Authorizer` with two methods:
  - `Authorize(ctx, action, resource)` returns allow or deny with the reasons;
  - `Scopes(ctx, action)` returns where the principal holds an action, for list filtering
    ([patterns](../architecture/authorization-patterns.md#c-list-filtering)).
- **Every command and every object read goes through it.** Handlers resolve the target object first,
  then ask. A route-level check alone is not enough.
- **Only stable cedar-go APIs in the decision path:** `cedar.Authorize`, `PolicySet`, `EntityMap`.
  `x/exp/schema/validate` runs in tests and CI to type-check policies against the schema; `x/exp/batch` is
  not used.
- **Guardrail policies** are `.cedar` files embedded in the binary, versioned with the release and
  reviewed like code. Administrators do not write Cedar.
- **Errors deny.** A policy that errors is skipped by Cedar; the authorizer treats any diagnostic error
  as a deny and logs it.
- **Entity ids are UUIDs,** never names or slugs, so a deleted place's id is never reused by a new one.
- **cedar-go is pinned** and updated through Dependabot, with the Cedar integration tests rerun.

## Consequences

- Authorization becomes a library call with a single shape, testable per role with table tests.
- Decisions are explainable: the audit log records which policy (and so which role assignment) allowed
  a write.
- The authorizer must load the right entities for each request; missing ancestors would deny, not allow.
- Follow-ups: the permission catalogue ([0014](0014-define-permissions-as-a-catalogue-and-roles-as-permission-sets.md)),
  scope depth ([0015](0015-grant-roles-at-a-scope-that-cascades-down-the-place-hierarchy.md)), the
  policy shape ([0016](0016-compile-role-assignments-into-cedar-policies-per-request.md)) and who
  administers ([0017](0017-only-organisation-administrators-manage-roles-and-assignments.md)).

## Constraints

- cedar-go requires the two most recent Go major versions.
- If cedar-go adds templates, revisit [0016](0016-compile-role-assignments-into-cedar-policies-per-request.md).

## Verification

Planned:
- A test per guardrail policy and per built-in role, with allow and deny cases.
- A property test that `Authorize` and `Scopes` agree for random place trees and assignments.
- CI validates every embedded policy against the Cedar schema with `x/exp/schema/validate`.

## References

- [Authorization architecture](../architecture/authorization.md) and
  [pattern playback](../architecture/authorization-patterns.md)
- [cedar-go](https://github.com/cedar-policy/cedar-go) and its
  [releases](https://github.com/cedar-policy/cedar-go/releases)
- [Cedar authorization](https://docs.cedarpolicy.com/auth/authorization.html),
  [operators](https://docs.cedarpolicy.com/policies/syntax-operators.html),
  [validation](https://docs.cedarpolicy.com/policies/validation.html)
- [OWASP API1:2023 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/)
- [Open Policy Agent](https://www.openpolicyagent.org/docs/latest/), [OpenFGA](https://openfga.dev/docs)
