# 0013: Choose between the Zanzibar, Azure and AWS models for granting access

Status: Proposed

## Problem statement

spaceweave needs one way to grant access that administrators manage, Cedar evaluates and auditors read
back. Three mature models are credible:
- **Zanzibar:** relationships between people and objects, interpreted through a schema.
- **Azure:** roles assigned to someone at a scope that the scope's children inherit.
- **AWS:** policies attached to people that name which actions they may take on which resources, limited by
  boundaries and guardrails.

Choosing badly leaves administrators with a model that doesn't fit how workplaces are run. Mixing models
gives two or more concepts, stores and answers to "who can?". This record compares the three and chooses
one.

## Context

### What spaceweave has to express

The [domain model](../research/market/domain-model.md#users--rbac) and the
[integration architecture](../architecture/integration-architecture.md) need:
- administrators of a venue whose rights cascade to its buildings, levels and spaces;
- teams that run one kind of resource, such as parking, in every venue;
- neighbourhood captains;
- team leads over their people's bookings;
- delegations with dates, which people set up themselves;
- devices bound to a space;
- connectors, jobs and API clients;
- privacy barriers no role can break ([personal data](../architecture/personal-data.md)).

Decisions are made in process by Cedar through cedar-go. Cedar's `in` is transitive over entity parents,
and its `like` operator matches wildcard patterns. cedar-go has no policy templates
([README](https://github.com/cedar-policy/cedar-go#comparison-to-the-rust-implementation)).

The proof of concept is a lab, so nothing in its earlier roles or capabilities has to be kept. Keeping
organisation-wide roles only is ruled out, because it has no per-place access.

### The Zanzibar model

Google's global authorization system, behind Drive, YouTube, Calendar and Cloud
([Zanzibar](https://research.google/pubs/zanzibar-googles-consistent-global-authorization-system/)).
- **Every grant is a relation tuple** `object#relation@subject`. The subject is a user or a userset such
  as `group:eng#member`.
- **A namespace configuration per object type** defines its relations and rewrite rules:
  - a union of relations, such as editor implying viewer;
  - computed usersets;
  - tuple-to-userset, which follows a `parent` relation, so access to a folder reaches its documents.
- **Its API** has check, read, expand ("who can?") and watch. A consistency token ("zookie") keeps checks at
  least as fresh as the change being protected.
- **Open-source descendants:** OpenFGA, SpiceDB and Ory Keto
  ([OpenFGA concepts](https://openfga.dev/docs/concepts),
  [SpiceDB schema](https://authzed.com/docs/spicedb/concepts/schema), [Ory Keto](https://www.ory.sh/docs/keto)).
- **GitHub's repository access is the standard worked example.** People and teams hold Read, Triage,
  Write, Maintain or Admin on each repository, and nested teams inherit their parent's access
  ([repository roles](https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/repository-roles-for-an-organization),
  [OpenFGA: GitHub](https://openfga.dev/docs/modeling/advanced/github)). Cedar's own GitApp example models
  it the same way, with sets of users on each repository
  ([GitApp](https://github.com/cedar-policy/cedar-examples/tree/main/cedar-policy-language-in-action/GitApp)).
- **Ownership and sharing are relations** like any other. Roles are relations ordered by implication.

### The Azure model

Azure role-based access control ([overview](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)).
- **A role assignment** joins three things: a security principal (user, group, service principal or
  managed identity), a role definition, and a scope.
- **Scopes form a tree:** management group › subscription › resource group › resource. An assignment at
  one level is inherited by everything beneath it
  ([scope](https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview)).
- **A role definition** lists `Actions`, `NotActions`, `DataActions` and `NotDataActions`, plus the
  `AssignableScopes` where it may be used. Operations are named `provider/resourceType/operation`, for
  example `Microsoft.Compute/virtualMachines/read`
  ([role definitions](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-definitions)).
  - `NotActions` subtracts from the role. It is not a deny.
  - Effective access is the union of every assignment.
- **Built-in roles:** Owner, Contributor and Reader, plus a role per service
  ([built-in roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles)).
  Organisations add custom roles
  ([custom roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles)).
- **Narrowing an assignment:**
  - conditions can limit it by attribute, so far for storage data
    ([conditions](https://learn.microsoft.com/en-us/azure/role-based-access-control/conditions-overview));
  - Privileged Identity Management makes assignments eligible or time-bound
    ([PIM](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure)).
- **Deny assignments** exist, but Azure creates them for managed applications and similar features, not
  administrators ([deny assignments](https://learn.microsoft.com/en-us/azure/role-based-access-control/deny-assignments)).

### The AWS model

AWS Identity and Access Management.
- **Actions are business operations** named `service:Operation`, such as `s3:GetObject`. Each has an
  access level (List, Read, Write, Permissions management, Tagging), resource types and condition keys
  ([Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/reference.html)).
- **Resources** are named by ARNs, and a policy limits its scope with ARN patterns in its `Resource`
  element ([Resource](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_resource.html)).
- **A policy** is a JSON document of statements, each with an effect (Allow or Deny), actions, resources and
  conditions such as time or MFA.
  - **Roles come as policies.** AWS-managed job-function policies such as AdministratorAccess,
    ReadOnlyAccess and ViewOnlyAccess act as built-in roles
    ([job functions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_job-functions.html)).
    Customer-managed policies, versioned, are the custom roles. Inline policies cover one-offs
    ([managed and inline](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html)).
  - Policies are attached to users, groups and roles.
- **Ceilings that grant nothing:**
  - permissions boundaries on a principal
    ([boundaries](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html));
  - service control policies on the organisation's accounts and organisational units
    ([SCPs](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)).
- **Evaluation:** default deny, an explicit Deny always wins, an Allow is required, and every ceiling that
  applies narrows the result
  ([evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)).
- **Tooling:**
  - the policy simulator ([testing policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html));
  - policy validation;
  - when each permission was last used;
  - an audit record of every call by its action name.

### The three models against spaceweave's scenario

The scenario:
- Acme has venues London and Manchester.
- Facilities London runs London, and Car parks runs every parking bay.
- Raj captains Trading, and Mia leads Sales.
- Sam books for Priya until 30 June.
- Kiosk 7 sits in the L3 kitchen.

| Situation | Zanzibar | Azure | AWS |
|---|---|---|---|
| Facilities London runs London | `venue:london#admin@group:facilities-london#member`; flows down `parent` | Workplace admin assigned to the group at London; inherited beneath | Group's policy allows `places:*` and `floorplans:*` on London's resource subtree |
| …and not Manchester | No tuple reaches Manchester | Manchester isn't under London | Manchester's names don't match the pattern |
| Car parks, every parking bay | `admin` on a `parking_bay` kind object that each bay has as a parent | An assignment at the organisation can't be limited to one kind without conditions | A condition on the resource's kind, or one statement per venue's parking subtree |
| Raj captains Trading | `captain` on the Trading neighbourhood | Captain assigned at the neighbourhood, if neighbourhoods are scopes | Policy on the neighbourhood's resources |
| Mia leads Sales | `lead` on team Sales; a booking reaches its owner's team | Needs a condition on the owner's group | Needs a condition on the owner's group |
| Sam books for Priya until 30 June | `delegate` on Priya, with an expiry | A time-bound assignment limited to Priya's records | A statement with `DateLessThan`, limited to Priya's records |
| Kiosk 7 checks people in | `device` on the L3 kitchen | Kiosk role assigned to the device at the L3 kitchen | Kiosk policy, with a boundary, on the L3 kitchen's resources |
| Nobody reads raw presence | A `forbid` guardrail outside the graph | Not expressible by administrators; a `forbid` guardrail | A guardrail Deny that binds administrators too |
| Ownership | `owner` is a relation | An attribute; a baseline role limited to one's own records | An attribute; a policy variable such as the principal's own id |
| What can Mia see? | List-objects over tuples | SQL over her assignments' scopes | Each candidate checked, or patterns turned into SQL |
| Who can publish London plans? | Expand the relation on London | Assignments at London and above, with groups expanded | The simulator, run against every principal |
| Scripts and integrations | Subjects in tuples; usually a separate model in practice | Service principals hold assignments like people | Application tokens hold policies and boundaries like people |

## Options

### Option A: The Zanzibar model

Every grant is a relationship stored in spaceweave's database. A versioned schema says:
- which relations imply which;
- how relations flow through `parent`;
- which computed relations are the permissions.

Roles are ordered relations, and custom roles are custom relations. Kinds, teams and neighbourhoods are
objects, and ownership is a relation. Cedar evaluates the schema, compiled to fixed policies, with the
relevant tuples loaded as entity parents.

Built as trial B: proof-of-concept branch `feat/authz-b-relationship-graph`, PR #72.

**Pros**
- One mechanism for administration, ownership, delegation, captaincy and devices.
- "What can I see?" and "who can?" come from the model, not from code beside it.
- Sharing one plan or room with one person or team is native.
- Familiar from GitHub and Google Drive.

**Cons**
- Kinds and teams have to become objects in the graph.
- A custom role is a schema change, so it needs versioning.
- Each request loads part of the graph, so it needs indexes and a depth limit.
- Guardrails sit outside the graph.
- Scripts and integrations fit less naturally.

### Option B: The Azure model

A role is a named set of actions, built in or custom. An assignment gives a role to a person, group or
application token at a scope: the organisation, a site, a building or a floor, inherited by everything
beneath it. An assignment can have a start and an end date. Effective access is the union of a principal's
own and its groups' assignments. Each assignment compiles into one Cedar `permit`, named by assignment id.

Built as the first version of trial A: commit `e8a0d03` on `feat/authz-a-scoped-assignments`.

**Pros**
- The simplest admin experience of the three: "this role, there", with dates.
- One table of grants; every allowed request names the assignment behind it.
- "Who can?" is a query over assignments at a scope and its ancestors.
- Close to Entra ID, which spaceweave's customers already administer.

**Cons**
- Scope is only a place. Kind-wide grants (parking) and team-wide grants (team leads) need conditions,
  which Azure itself supports only narrowly.
- No deny. A privacy barrier has to be a fixed guardrail that administrators can't see or change.
- Ownership and delegation are roles limited to someone's records, not first-class.

### Option C: The AWS model

Access comes from policies. A policy is a JSON document of statements, each allowing or denying actions on
resources, optionally under conditions.
- **Actions** are business operations named `service:Operation`, such as `floorplans:ApproveFloorPlan` or
  `places:CreateSite`. Each has an access level and the resource types it applies to.
- **Every resource has a hierarchical name,** such as
  `srn:spaceweave:places::site/<id>/building/<id>/floor/<id>`. A policy limits its scope with wildcard
  patterns over these names, so "London and everything in it" is `site/<london>/*`.
- **Roles are policies:**
  - spaceweave-managed policies are built-in and immutable, such as AdministratorAccess, ReadOnlyAccess
    and FloorPlansFullAccess;
  - customer-managed policies, kept in versions, are the custom roles;
  - inline policies cover one-offs.
- **Attachment:** any of them attaches to people, groups and application tokens.
- **Ceilings that grant nothing:**
  - permissions boundaries on people and tokens;
  - guardrails on the organisation or a site, which bind administrators too.
- **Evaluation in Cedar:** default deny, an explicit Deny wins, an Allow is required, and boundaries and
  guardrails narrow the result.
  - Allow compiles to `permit`, Deny to `forbid`, and ceilings to `forbid … unless`.
  - Action wildcards expand against the catalogue, and resource patterns use Cedar's `like`.
  - Each decision names the policy, version and statement that decided it.
- **Tooling:** a policy simulator, validation of documents, an actions reference, and when each permission
  was last used.

Built as trial A: proof-of-concept branch `feat/authz-a-scoped-assignments`, PR #71.

**Pros**
- Every role is a readable document. Built-in, custom and one-off roles share one grammar, and so do
  people, groups and scripts.
- Scope is as fine as the resource names allow: a site, a floor, one plan, or a pattern across sites.
- Explicit Deny, boundaries and guardrails cover privacy barriers and delegated administration in the
  model, where administrators can see them.
- Mature tooling to copy: the simulator, validation, and when permissions were last used.

**Cons**
- The most to learn: statements, wildcards, conditions and resource names.
- "Who can?" means simulating every principal, and lists are filtered by checking each candidate.
- Ownership and team-wide grants need conditions or policy variables.
- Guardrails bind administrators too, so a careless one can lock everyone out.

## Recommendation

Undecided until the trials have been used in the admin UI. The AWS and Zanzibar models run side by side
in the proof of concept, and the Azure model is the earlier version of trial A. They are judged on:
- how quickly an administrator grants, reviews and revokes the scenario's access;
- how clearly the UI explains why someone can or can't do something;
- the "who can?" and "what can I see?" answers, and their speed;
- how each handles scripts and integrations;
- the code, storage and per-request cost each needs.

## Decision

Pending the trial. Whichever model is chosen:
- it is the only way access is granted, apart from guardrails;
- Cedar actions are named after business operations, one per operation, and grouped for roles and access
  levels;
- the other two models are recorded here as rejected, with what the trial showed.

## Consequences

- **Zanzibar** makes ownership and sharing uniform and puts listing in the model. spaceweave then owns the
  schema, the graph and the graph's performance.
- **Azure** gives the simplest administration and storage. Kind-wide and team-wide grants, and listing,
  need work beside the model.
- **AWS** gives the most expressive and best-tooled administration. Administrators need help to write
  good policies, and "who can?" is expensive.
- **Either way,** delegation that people set up themselves is an exception to "only organisation
  administrators manage access", and needs its own record.

## Constraints

- The trials cover sites, buildings, floors and floor plans only. Kinds, neighbourhoods, bookings and
  devices in the scenario are argued, not trialled.
- cedar-go has no templates or partial evaluation, and its schema validation is experimental.

## Verification

- **Zanzibar:** proof-of-concept branch `feat/authz-b-relationship-graph` (PR #72).
- **Azure:** commit `e8a0d03` on `feat/authz-a-scoped-assignments`.
- **AWS:** proof-of-concept branch `feat/authz-a-scoped-assignments` (PR #71).
- Each has a seeded demo of the scenario and tests of its decisions against Postgres.

## References

- **Zanzibar:**
  - [Zanzibar: Google's consistent, global authorization system](https://research.google/pubs/zanzibar-googles-consistent-global-authorization-system/)
  - [OpenFGA concepts](https://openfga.dev/docs/concepts), [OpenFGA: modelling GitHub](https://openfga.dev/docs/modeling/advanced/github)
  - [SpiceDB schema](https://authzed.com/docs/spicedb/concepts/schema), [Ory Keto](https://www.ory.sh/docs/keto)
  - [GitHub repository roles](https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/repository-roles-for-an-organization)
- **Azure:**
  - [Azure RBAC overview](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)
  - [scope](https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview)
  - [role definitions](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-definitions)
  - [built-in roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles)
  - [custom roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/custom-roles)
  - [deny assignments](https://learn.microsoft.com/en-us/azure/role-based-access-control/deny-assignments)
  - [conditions](https://learn.microsoft.com/en-us/azure/role-based-access-control/conditions-overview)
  - [Privileged Identity Management](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure)
- **AWS:**
  - [Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/reference.html)
  - [Resource element](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_resource.html)
  - [managed and inline policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_managed-vs-inline.html)
  - [job-function policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_job-functions.html)
  - [permissions boundaries](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html)
  - [service control policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
  - [evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
  - [testing policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html)
- **Cedar:**
  - [cedar-go](https://github.com/cedar-policy/cedar-go)
  - [map actions to the business domain](https://docs.cedarpolicy.com/bestpractices/bp-map-actions.html)
  - [GitApp example](https://github.com/cedar-policy/cedar-examples/tree/main/cedar-policy-language-in-action/GitApp)
- **spaceweave:**
  - [domain model: users and RBAC](../research/market/domain-model.md#users--rbac)
  - [identity](../architecture/identity.md)
