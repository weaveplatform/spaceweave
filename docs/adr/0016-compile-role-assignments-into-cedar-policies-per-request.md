# 0016: Compile role assignments into Cedar policies for each request

Status: Proposed

The options are played back, with diagrams and example policies, in
[authorization patterns](../architecture/authorization-patterns.md#a-cedar-modelling).

## Problem statement

Roles and their assignments are data that administrators change at any time; Cedar evaluates
policies. Something has to turn "this group holds Site administrator at London" into a Cedar decision.
The choice decides how readable decisions are, what has to be loaded per request, and how close
spaceweave stays to Cedar's own patterns.

## Context

- **Cedar's documented role patterns**
  ([implementing roles](https://docs.cedarpolicy.com/bestpractices/bp-implementing-roles.html)):
  - roles as groups the principal is `in`, with a policy per role. Scoping a role to one place needs a
    group per role and place
    ([roles with groups](https://docs.cedarpolicy.com/bestpractices/bp-implementing-roles-groups.html));
  - policy templates linked per assignment, `permit(principal == ?principal, action in [...], resource
    in ?resource)`, which is exactly the shape of a scoped assignment
    ([roles with templates](https://docs.cedarpolicy.com/bestpractices/bp-implementing-roles-templates.html)).
- **cedar-go does not support templates.** Its README lists "support for policy templates" among what
  it does not yet include, and since v1.9.0 non-empty `templates` or `templateLinks` are errors
  ([README](https://github.com/cedar-policy/cedar-go#comparison-to-the-rust-implementation),
  [v1.9.0](https://github.com/cedar-policy/cedar-go/releases/tag/v1.9.0)).
- cedar-go does evaluate **entity tags** (`hasTag`, `getTag`).
- Administrators never write Cedar ([0013](0013-decide-authorization-with-cedar-behind-one-authorizer.md)).

## Options

### Option A1: Compile each assignment into a policy, per request

The authorizer loads the principal's assignments and its groups' assignments, and writes one static
policy for each, in the template-linked shape, annotated with the assignment and role ids.

**Pros**
- Uses only stable cedar-go features; the policies read exactly like Cedar's template pattern.
- The decision's reasons are assignment ids: "allowed by Facilities London, Site administrator at London".
- Changing a role or an assignment changes the next request, with nothing to synchronise.
- If cedar-go adds templates, this becomes a template plus links with the same meaning.

**Cons**
- The policy set differs per principal; nothing is precompiled across users.

### Option A2: One policy per role, scopes in entity tags

`permit(principal, action in [role's actions], resource) when { principal.hasTag("role-id") && resource
in principal.getTag("role-id") }`, with the principal's scopes per role put in its tags.

**Pros**
- One policy per role; the policy set changes only when roles change.

**Cons**
- Group grants must be merged into the user's tags in Go first, so part of the logic is outside Cedar.
- The reasons name the role, not the assignment.
- A scope's kind and audience parts don't fit in a tag, so each combination needs its own policy.

### Option A3: Roles as groups, one per role and scope

`User::"u" in RoleAt::"site-admin@london"`, and a policy per role-and-place group.

**Pros**
- Cedar's documented first pattern.

**Cons**
- Groups grow as roles × places × kinds × audiences, and each still needs a policy to carry its scope.

### Option A4: Native templates

**Cons**
- Not available in cedar-go. Kept as the future shape of A1.

### Option A5: Role checks in Go, Cedar for guardrails only

**Cons**
- Two engines decide; the cascade and explanations are written by hand.

## Recommendation

A1. It keeps every role decision inside Cedar, gives the most useful explanations, and has a clear
upgrade path to native templates.

## Decision

Proposed, to be confirmed:
- For each request the authorizer builds a policy set of:
  - the embedded guardrail policies (forbid);
  - one compiled `permit` per assignment of the principal or of a group it is in.
- A compiled policy has the policy id `a:<assignment id>` and the annotations `@assignment` and `@role`.
- The principal clause is `principal == User::"…"` (or `Application::"…"`) for a direct assignment, and
  `principal in Group::"…"` for a group's.
- The action clause lists the role's permissions that can apply at the assignment's scope.
- The resource clause is `resource in <place>::"…"` for the scope's where part
  ([0015](0015-scope-role-assignments-by-place-kind-and-audience.md)).
- A scope's what part becomes `when { resource.kind in [...] }`, with label tests.
- A scope's whose part becomes `when { resource.owner in Group::"…" }`.
- Compiled text is built from ids only through cedar-go's AST, never by string concatenation.

## Consequences

- Per-request cost grows with the number of assignments a person has, which is small.
- The "why can I?" view and the audit log both come from the decision's reasons.

## Constraints

- Revisit when cedar-go supports templates.

## Verification

Planned:
- Table tests with one case per built-in role and scope.
- A fuzz test that compiled policies round-trip through cedar-go's parser.

## References

- [Authorization patterns: Cedar modelling](../architecture/authorization-patterns.md#a-cedar-modelling)
- [cedar-go](https://github.com/cedar-policy/cedar-go)
- [Cedar templates](https://docs.cedarpolicy.com/policies/templates.html)
