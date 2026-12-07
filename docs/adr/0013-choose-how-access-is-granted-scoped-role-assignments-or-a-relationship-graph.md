# 0013: Choose how access is granted: scoped role assignments or a relationship graph

Status: Proposed

## Problem statement

Every grant of access in spaceweave needs one shape that administrators manage, the authorizer
evaluates and auditors read back. The two candidates are:
- **scoped role assignments:** a role given to someone at a place;
- **a relationship graph:** a relationship between someone and an object, interpreted through a schema.

The choice fixes the admin experience, the storage model, how "what can I see?" and "who can?" are
answered, and how records that people own, such as delegations, are handled. Mixing the two gives two
concepts to explain, two stores and two answers to "who can?", so this record chooses one.

## Context

- **What has to be expressible.** The domain model and the integration architecture need:
  - roles for people and groups at a place that cascade down organisation › venue › building › level ›
    space;
  - teams that run one kind of resource, such as parking, across every venue;
  - neighbourhood captains;
  - team leads over their people's bookings;
  - delegations with validity dates, which people set up themselves;
  - devices bound to a space;
  - connectors, jobs and API clients;
  - privacy barriers no role can break.

  Sources: [domain model](../research/market/domain-model.md#users--rbac),
  [integration architecture](../architecture/integration-architecture.md),
  [personal data](../architecture/personal-data.md).
- **Engine.** Decisions are made in process by Cedar through cedar-go, the chosen policy engine, which
  will get its own record. Cedar's `in` is transitive over entity parents, and an entity can have several
  parents. cedar-go has no policy templates
  ([README](https://github.com/cedar-policy/cedar-go#comparison-to-the-rust-implementation)). Cedar
  documents both role-based and relationship-based patterns
  ([patterns](https://docs.cedarpolicy.com/overview/patterns.html)).
- **Who administers.** Only organisation administrators manage roles and grants. Delegation by the person
  delegating is the one self-service case both options need.
- **What exists.** The proof of concept has users, groups from single sign-on, built-in and custom roles,
  and a role-assignment table with a `scope` column, at present always the organisation. It has no
  per-place access.
- **Market.**
  - Jamf Pro attaches roles to accounts with one site each
    ([accounts](https://developer.jamf.com/jamf-pro/reference/get_v1-accounts-id)).
  - Azure RBAC assigns a role to a principal at a scope that its children inherit
    ([scope](https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview)).
  - Google Zanzibar and OpenFGA store relationship tuples and compute permissions from a schema
    ([Zanzibar](https://research.google/pubs/zanzibar-googles-consistent-global-authorization-system/),
    [OpenFGA concepts](https://openfga.dev/docs/concepts)).
- **Other designs considered and set aside before this record:**
  - Jamf-style site access: no captains, kind-wide teams or team leads.
  - Roles held only in the identity provider: undoes Google and Okta support, and multiplies groups.
  - Rules over HR attributes: "who can?" can't be answered from stored data.
  - Admin-authored policy: misconfiguration risk, and list filtering breaks.

  Any of these can still be layered on later.

### How each option handles the roadmap

The scenario: Acme has venues London and Manchester. Facilities London runs London. Car parks runs every
parking bay. Raj captains the Trading neighbourhood. Mia leads Sales. Sam books for Priya until 30 June.
Kiosk 7 sits in the L3 kitchen.

| Situation | A: scoped role assignments | B: relationship graph |
|---|---|---|
| Facilities London administers London | Workplace admin, where London | `venue:london#admin@group:facilities-london#member` |
| …and not Manchester | Manchester isn't under London | No tuple reaches Manchester |
| Car parks, every parking bay | Booking admin, where organisation, what `parking_bay` | `kind:parking_bay#admin@group:car-parks#member`; a bay's parents are its place and its kind |
| Raj captains Trading | Captain, where neighbourhood Trading | `neighbourhood:trading#captain@user:raj` |
| Mia leads Sales | Booking admin, whose Sales | `team:sales#lead@user:mia`; a booking reaches its owner's team |
| Sam books for Priya until 30 June | Delegate, whose Priya, valid until 30 June, created by Priya | `user:priya#delegate@user:sam`, valid until 30 June, written by Priya |
| Kiosk 7 checks people in at L3 kitchen | Kiosk role, where the L3 kitchen | `space:l3-kitchen#device@device:kiosk-7` |
| Nobody reads raw presence | Embedded `forbid` guardrail | Embedded `forbid` guardrail; graphs only grant |
| What can Mia see? | SQL over her assignments: places, kinds, audiences | List-objects over tuples, by recursive SQL |
| Who can publish London plans? | Query assignments, expand groups; kind and audience make some answers conditional | Expand the relation on London |
| Who owns a plan or booking | The owner is an attribute; the Member role, whose self, covers it | `owner` is a tuple like any other |

## Options

### Option A: Every grant is a scoped role assignment

A role is a named set of permissions with no scope. An assignment gives a role to a person, group, API
client, device, connector or job at a scope, with optional start and end dates. The scope has three parts:
- **where:** a node of the place tree, covering everything beneath it;
- **what:** kinds and labels, optional;
- **whose:** an audience group, optional.

Built-in roles such as Member, Delegate, Captain and Kiosk cover what other designs treat as relationships.
Each request compiles the principal's assignments into one Cedar `permit` each, named by assignment id.

**Pros**
- The model administrators already know from Azure, Jamf and most SaaS products: "this role, there".
- One table holds every grant; "why can I?" names the assignment.
- Kind-wide and team-wide grants are first-class, through `what` and `whose`.
- Assignments are rows, which compile into policies, so they stay readable once cedar-go adds templates.

**Cons**
- Records people own need built-in roles with a `whose: self` or `whose: <person>` scope, which is less
  natural than "owner".
- "What can I see?" and "who can?" are SQL built beside Cedar, with an agreement test.
- Three scope parts for the admin UI to explain.
- Fine-grained sharing of one object with one person means an assignment per object.

### Option B: Every grant is a relationship tuple

Every grant is `object#relation@subject`. The subject is a person, an application, a device or a userset
such as `group:sales#member`, and a tuple may carry an expiry. A versioned schema says:
- which relations imply which;
- how relations flow through `parent`;
- which computed relations are the permissions.

Kinds, teams and neighbourhoods are objects with relations of their own. Custom roles become custom
relations. Tuples live in spaceweave's database, written in the same transaction as the records they
describe. The schema compiles to fixed Cedar policies, and each request loads the relevant tuples as entity
parents.

**Pros**
- One mechanism for administration and for ownership, delegation, captaincy and devices.
- "What can I see?" and "who can?" come from the same model as checks.
- Sharing one plan or room with one person or team is native, which suits collaboration features later.
- Kinds as objects make "parking bays in every venue" a plain relation.

**Cons**
- A newer model for administrators: relations on objects, not roles at places.
- Custom roles become schema changes, which need versioning and migration.
- Loading the graph for each request costs more than loading a principal's assignments, so it needs
  indexes and a bounded traversal depth.
- Without OpenFGA, spaceweave owns the graph evaluation and its consistency. With OpenFGA, it runs
  another service in every region.

### Option C: Keep organisation-wide roles

The proof of concept's current model.

**Pros**
- Nothing to build.

**Cons**
- No per-place access. Every situation in the table except the privacy barrier fails.

## Recommendation

Undecided. The two options are being built as trials in the proof of concept, on separate branches, each
with the same demo scenario, so they can be compared in the admin UI rather than on paper. The trials
are judged on:
- how quickly an administrator can grant, review and revoke access for the scenario;
- how clearly the UI explains why someone can or can't do something;
- the answers to "who can?" and "what can I see?", and their speed;
- the code and storage each needs, and the cost of each request.

Option C is rejected either way.

## Decision

Pending the trial. Whichever option is chosen:
- it is the only way access is granted, apart from embedded privacy guardrails;
- the other option is recorded here as rejected, with the trial's findings;
- follow-up records cover the permission catalogue, administration, delegation self-service and the
  separation from the booking rules engine.

## Consequences

- Choosing A makes the admin experience familiar and keeps storage simple. List and "who can?" queries
  have to be built and kept in agreement with Cedar.
- Choosing B makes ownership and sharing uniform and puts listing in the model. The schema, the graph
  store and its performance become spaceweave's to own.
- Either way, delegation self-service is an exception to "only organisation administrators manage access",
  and needs its own record.

## Constraints

- The proof of concept covers sites, buildings, floors and floor plans only. Kinds, neighbourhoods,
  bookings and devices in the table above are argued, not trialled.
- cedar-go's schema validation is experimental and only runs in tests. It has no templates and no partial
  evaluation.

## Verification

Planned:
- Trial A, scoped role assignments: branch `feat/authz-a-scoped-assignments` in the proof of concept.
- Trial B, relationship graph: branch `feat/authz-b-relationship-graph` in the proof of concept.
- Each trial includes an agreement test between its check and its list query, and a seeded demo of the
  scenario.

## References

- [cedar-go](https://github.com/cedar-policy/cedar-go),
  [Cedar patterns](https://docs.cedarpolicy.com/overview/patterns.html),
  [Cedar: implementing roles](https://docs.cedarpolicy.com/bestpractices/bp-implementing-roles.html)
- [Zanzibar: Google's consistent, global authorization system](https://research.google/pubs/zanzibar-googles-consistent-global-authorization-system/),
  [OpenFGA concepts](https://openfga.dev/docs/concepts)
- [Azure RBAC scope](https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview),
  [Jamf Pro accounts](https://developer.jamf.com/jamf-pro/reference/get_v1-accounts-id)
- [Domain model: users and RBAC](../research/market/domain-model.md#users--rbac),
  [identity](../architecture/identity.md)
