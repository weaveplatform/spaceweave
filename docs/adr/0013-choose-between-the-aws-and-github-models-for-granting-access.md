# 0013: Choose between the AWS model and the GitHub model for granting access

Status: Proposed

## Problem statement

spaceweave needs one way to grant access that administrators manage, Cedar evaluates and auditors read
back. Two mature products show the two credible shapes:
- **AWS:** roles are assigned to people at a scope.
- **GitHub:** people and teams hold a role on each resource.

Choosing badly leaves administrators with a model that doesn't fit how workplaces are run. Mixing the two
gives two concepts, two stores and two answers to "who can?". This record compares them and chooses one.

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

Decisions are made in process by Cedar through cedar-go. Cedar's `in` is transitive over entity parents.
cedar-go has no policy templates
([README](https://github.com/cedar-policy/cedar-go#comparison-to-the-rust-implementation)). The
proof of concept is a lab: nothing in its current roles or capabilities has to be kept.

### How AWS grants access

- **Actions are API operations,** named `service:Operation` in PascalCase: `s3:GetObject`,
  `ec2:RunInstances`, `iam:CreateRole`. A few are permission-only, such as `iam:PassRole`, which stops
  people lending a service more power than they hold.
  - The [Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/reference.html)
    gives each action its resource types, its condition keys and an access level: List, Read, Write,
    Permissions management or Tagging.
  - Actions are grouped by wildcard prefixes, such as `ec2:Describe*`.
- **Policies are statements** of effect, actions, resources and conditions. They attach to identities
  (users, groups, roles) or to resources (a bucket policy). They are capped by permissions boundaries and
  by organisation-wide service control policies.
  - Evaluation is default deny, an explicit deny wins, and every ceiling that applies narrows the result
    ([evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)).
- **Scope** comes from resource ARNs with path wildcards, from tags compared with the principal's tags
  ([ABAC](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction_attribute-based-access-control.html)),
  and from conditions such as MFA or time. The organisation's tree of accounts cascades ceilings, not
  grants.
- **Roles for people:**
  - AWS publishes job-function policies such as AdministratorAccess, PowerUserAccess, ViewOnlyAccess and
    SecurityAudit ([job functions](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_job-functions.html)),
    and customers write their own.
  - IAM Identity Center assigns a **permission set** to a user or group **for an account**
    ([permission sets](https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsetsconcept.html)).
    That is role × principal × scope.
- **Tooling:** Access Analyzer validates policies and reports unused and external access; the policy
  simulator answers "would this be allowed?"; last-accessed data shows what is used; CloudTrail records
  every call by its action name.
- **Sharing** between accounts goes through resource policies and AWS Resource Access Manager. It is not a
  general relationship graph.

### How GitHub grants access

- **Roles live on each repository:** Read, Triage, Write, Maintain and Admin. Each one includes the
  powers of the ones before it
  ([repository roles](https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/repository-roles-for-an-organization)).
- **A grant is a relationship between a person or team and a repository,** with one of those roles.
  - Teams can be nested, and child teams inherit their parent team's access
    ([teams](https://docs.github.com/en/organizations/organizing-members-into-teams/about-teams)).
  - When access comes by several routes, the highest role wins.
- **Organisation-wide access:** every member gets the organisation's base permission on every repository
  ([base permissions](https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/setting-base-permissions-for-an-organization)).
  Organisation owners administer every repository.
- **Custom repository roles** take a base role and add fine-grained permissions to it
  ([custom repository roles](https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/about-custom-repository-roles)).
- **Ownership is structural:** a repository belongs to its organisation or user, and issues and pull
  requests belong to their repository.
- **Applications and fine-grained tokens** use a different, AWS-like shape: a permission level per
  category (contents, issues, metadata), on a chosen list of repositories
  ([fine-grained token permissions](https://docs.github.com/en/rest/authentication/permissions-required-for-fine-grained-personal-access-tokens)).
- **The same shape in other tools:**
  - GitHub is the standard worked example of relationship-based access: OpenFGA models it as relations on
    organisations, teams and repositories
    ([OpenFGA: GitHub](https://openfga.dev/docs/modeling/advanced/github)).
  - Cedar's own GitApp example gives each repository sets of admins, contributors and reporters, and
    permits `when { principal in resource.admins }`
    ([GitApp](https://github.com/cedar-policy/cedar-examples/tree/main/cedar-policy-language-in-action/GitApp)).
  - Google Zanzibar generalises the same idea to tuples interpreted by a schema
    ([Zanzibar](https://research.google/pubs/zanzibar-googles-consistent-global-authorization-system/)).

### The two models against spaceweave's needs

The scenario:
- Acme has venues London and Manchester.
- Facilities London runs London, and Car parks runs every parking bay.
- Raj captains Trading, and Mia leads Sales.
- Sam books for Priya until 30 June.
- Kiosk 7 sits in the L3 kitchen.

| Situation | AWS model | GitHub model |
|---|---|---|
| Facilities London runs London | Workplace admin, assigned to the group at London; London's places inherit it | Group holds `admin` on London; places inherit it through `parent` |
| …and not Manchester | Manchester isn't under London | Nothing links the group to Manchester |
| Car parks, every parking bay | Assignment at the organisation, limited to kind `parking_bay` | `admin` on a `parking_bay` kind object that every bay has as a second parent |
| Raj captains Trading | Captain, assigned at the Trading neighbourhood | `captain` on the Trading neighbourhood |
| Mia leads Sales | Assignment limited to records whose owner is in Sales | `lead` on team Sales; a booking reaches its owner's team |
| Sam books for Priya until 30 June | Delegate role, limited to Priya's records, with an end date | `delegate` on Priya, with an end date |
| Kiosk 7 checks people in | Kiosk role, assigned at the L3 kitchen | `device` on the L3 kitchen |
| Nobody reads raw presence | `forbid` guardrail, like a service control policy | `forbid` guardrail; relationships only grant |
| Ownership of a booking or plan | An attribute; a baseline role limited to the person's own records | `owner` is a relationship like any other |
| What can Mia see? | SQL over her assignments | List objects over relationships |
| Who can publish London plans? | Query assignments, expand groups | Expand the relation on London |
| Scripts and integrations | Same assignments | Usually a separate, AWS-like model, as GitHub's fine-grained tokens show |

### What both models agree on

- **Name actions after business operations,** one per operation, typed by the resources they apply to.
  Examples: AWS's `s3:GetObject`, Cedar's
  [map actions to the business domain](https://docs.cedarpolicy.com/bestpractices/bp-map-actions.html)
  guidance, and its `viewPhoto` examples.
- **Group actions for people:** AWS by access level and job-function policy, GitHub by ordered roles.
  In Cedar these are action groups, not wildcards.
- **Default deny, and a deny that no grant can override.**

## Options

### Option A: The AWS model, roles assigned at a scope

A role is a named set of actions, built in or custom, with no scope. An assignment gives a role to a person,
group, API client, device, connector or job at a scope, optionally with dates. The scope has three parts:
- **where:** a place, covering everything beneath it;
- **what:** kinds and labels, optional;
- **whose:** an audience group, optional.

Guardrails are `forbid` policies, like service control policies. This is trial A.

**Pros**
- The model most administrators already know, from AWS, Azure and most business software.
- One table of grants; every allowed request names the assignment behind it.
- One model for people and for scripts, devices and connectors.
- Kind-wide and team-wide grants are part of the scope.

**Cons**
- Ownership, delegation and captaincy are roles limited to someone's records. That works, but is less
  direct than "owner of" or "delegate for".
- "What can I see?" and "who can?" are SQL built beside Cedar, kept honest by an agreement test.
- Three parts of a scope to explain in the admin UI.

### Option B: The GitHub model, roles held on each resource

Every grant is a relationship between a subject and an object: a person, team, application or device, and a
place, kind, team, plan or booking. A schema says which relations imply which, and how they flow through
`parent`. Roles become ordered relations, such as viewer below editor below admin. Custom roles become custom
relations, and ownership is a relation. The relationships are stored in spaceweave's database and evaluated by
Cedar. This is trial B.

**Pros**
- One mechanism for administration, ownership, delegation, captaincy and devices.
- "What can I see?" and "who can?" come from the same model as each check.
- Sharing one plan or room with one person or team is native.
- Familiar to anyone who manages repository access on GitHub.

**Cons**
- Kinds and teams have to become objects in the graph.
- A custom role is a change to the schema, so it needs versioning.
- Each request loads part of the graph, so it needs indexes and a depth limit.
- Scripts and integrations fit less naturally. GitHub itself uses an AWS-like model for them.

### Option C: Keep organisation-wide roles

The proof of concept's model before the trials.

**Pros**
- Nothing to build.

**Cons**
- No per-place access, so it fails the scenario.

## Recommendation

Undecided until both trials have been used in the admin UI. They are judged on:
- how quickly an administrator grants, reviews and revokes the scenario's access;
- how clearly the UI explains why someone can or can't do something;
- the "who can?" and "what can I see?" answers, and their speed;
- how each handles scripts and integrations;
- the code, storage and per-request cost each needs.

Option C is rejected.

## Decision

Pending the trial. Whichever model is chosen:
- it is the only way access is granted, apart from guardrail `forbid` policies;
- Cedar actions are named after business operations, one per operation, and grouped into action groups
  for roles and for access levels;
- the other model is recorded here as rejected, with what the trial showed.

## Consequences

- **Choosing the AWS model** keeps the admin experience familiar and the storage simple. Listing and
  "who can?" have to be built beside Cedar.
- **Choosing the GitHub model** makes ownership and sharing uniform and puts listing in the model.
  spaceweave then owns the schema, the graph and the graph's performance.
- **Either way:**
  - delegation that people set up themselves is an exception to "only organisation administrators manage
    access", and needs its own record;
  - the action catalogue and its groups need their own record.

## Constraints

- The trials cover sites, buildings, floors and floor plans only. Kinds, neighbourhoods, bookings and
  devices above are argued, not trialled.
- cedar-go has no templates or partial evaluation, and its schema validation is experimental.

## Verification

Planned:
- **Trial A, the AWS model:** proof-of-concept branch `feat/authz-a-scoped-assignments`.
- **Trial B, the GitHub model:** proof-of-concept branch `feat/authz-b-relationship-graph`.
- Each trial has a seeded demo of the scenario, and a test that its check and its list query agree.

## References

- **AWS:**
  - [Service Authorization Reference](https://docs.aws.amazon.com/service-authorization/latest/reference/reference.html)
  - [policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
  - [job-function policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_job-functions.html)
  - [IAM Identity Center permission sets](https://docs.aws.amazon.com/singlesignon/latest/userguide/permissionsetsconcept.html)
  - [ABAC](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction_attribute-based-access-control.html)
- **GitHub:**
  - [repository roles](https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/repository-roles-for-an-organization)
  - [base permissions](https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/setting-base-permissions-for-an-organization)
  - [teams](https://docs.github.com/en/organizations/organizing-members-into-teams/about-teams)
  - [custom repository roles](https://docs.github.com/en/enterprise-cloud@latest/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/about-custom-repository-roles)
  - [fine-grained token permissions](https://docs.github.com/en/rest/authentication/permissions-required-for-fine-grained-personal-access-tokens)
- **Relationship-based access:**
  - [OpenFGA: modelling GitHub](https://openfga.dev/docs/modeling/advanced/github)
  - [Zanzibar](https://research.google/pubs/zanzibar-googles-consistent-global-authorization-system/)
- **Cedar:**
  - [cedar-go](https://github.com/cedar-policy/cedar-go)
  - [map actions to the business domain](https://docs.cedarpolicy.com/bestpractices/bp-map-actions.html)
  - [fine-grained permissions](https://docs.cedarpolicy.com/bestpractices/bp-fine-grained-permissions.html)
  - [GitApp example](https://github.com/cedar-policy/cedar-examples/tree/main/cedar-policy-language-in-action/GitApp)
- **spaceweave:**
  - [domain model: users and RBAC](../research/market/domain-model.md#users--rbac)
  - [identity](../architecture/identity.md)
