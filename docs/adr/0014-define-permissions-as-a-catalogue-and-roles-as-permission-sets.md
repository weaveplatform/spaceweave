# 0014: Define permissions as a code-owned catalogue, and roles as named sets of permissions

Status: Proposed

## Problem statement

Organisations want roles that fit how they run their estate:
- a reception desk that manages visits but not floor plans;
- an allocation manager who runs and publishes seating plans but can't change rules;
- an integration administrator who rotates credentials but can't read bookings;
- a privacy officer who answers subject access requests.

Across nine pillars, from branding to retention. That needs permissions fine
enough to compose, and custom roles built from them, next to the built-in roles spaceweave ships. If
permissions are coarse, every organisation gets admin-or-nothing; if their identifiers are unstable,
every rename breaks stored roles.

## Context

- **Jamf Pro**, which the requirement points to:
  - An API role is `{id, displayName, privileges[]}`, and the catalogue is a list of privilege strings
    from `GET /v1/api-role-privileges`
    ([API role](https://developer.jamf.com/jamf-pro/reference/getoneapirole),
    [privileges](https://developer.jamf.com/jamf-pro/reference/get_v1-api-role-privileges)).
  - Privileges are display strings such as "Read Computers". User accounts have a separate
    `privilegeLevel` (Administrator, Auditor, Enrollment, Custom)
    ([accounts](https://developer.jamf.com/jamf-pro/reference/get_v1-accounts-id)).
  - Worth copying: roles as plain lists of privileges, a catalogue endpoint, the same roles for API
    clients. Worth avoiding: identifiers that are display text, and two separate models for people and
    API clients.
- **Cedar** models each permission as an action (`Action::"floorplan.publish"`), and actions can belong
  to action groups declared in the schema
  ([schema](https://docs.cedarpolicy.com/schema/human-readable-schema.html)).
- **The domain** already separates administering a place from booking it. Who may *book* what is set by
  booking `Rule` and `Entitlement`, not by roles ([domain model](../research/market/domain-model.md#space-rules--availability)).

## Options

### Option A: Coarse capabilities (view, edit, administer)

**Pros**
- Few to explain.

**Cons**
- A front desk can't be given booking administration without floor-plan administration.

### Option B: A catalogue of fine-grained permissions with stable ids; roles are named sets of them

**Pros**
- Composes into any role an organisation needs.
- One id is the Cedar action, the API value and the audit value.

**Cons**
- A longer list to present in the admin UI; it needs grouping and wording.

### Option C: Per-object CRUD permissions generated for every entity type

**Pros**
- Mechanical and complete.

**Cons**
- The privilege explosion seen in Jamf: several permissions per feature, and names that describe
  tables, not jobs.

## Recommendation

Option B, with permissions named for the job (`floorplan.publish`), not the table.

## Decision

- **A permission** is defined in code, and has:
  - an id: lower-case and dotted (`area.object.verb`), never renamed or reused; a retired one is marked
    deprecated and kept;
  - a title and description, which the admin UI shows;
  - its pillar, which is also its group in the UI (Organisation and branding, Places and floor plans,
    Bookable, Space allocation, Bookings, Rules and availability, People and access, Integration,
    System events and history);
  - the scope kinds it can be granted at: `organisation` only, or any place scope
    ([0015](0015-scope-role-assignments-by-place-kind-and-audience.md));
  - whether it needs step-up: the four actions in [identity](../architecture/identity.md#policies),
    and the other permissions that change access, rules or personal data.
- **Each permission is one Cedar action** with the same id. The catalogue and the Cedar schema are
  generated from one Go source, so they can't drift.
- **A role** is a name, a description and a list of permission ids. It carries no scope: scope belongs to
  the assignment ([0015](0015-scope-role-assignments-by-place-kind-and-audience.md)).
  - **Built-in roles** are defined in code, can't be edited or deleted, and change only with a release.
  - **Custom roles** are data, created by organisation administrators
    ([0017](0017-only-organisation-administrators-manage-roles-and-assignments.md)).
- **People, groups and API clients all receive roles the same way.** There is no separate model for
  API clients. Devices, connectors and jobs have fixed policies instead
  ([0020](0020-bound-non-human-principals-by-their-channel.md)).
- **Roles grant; they never deny.** There is no deny permission and no negative role.
- **Roles govern administering and acting for others.** Booking for yourself is the member baseline,
  and delegations, hosting and approvals are relationship policies
  ([0018](0018-authorize-ownership-delegation-and-hosting-with-relationship-policies.md)). Whether a booking
  is allowed now is the rules engine's decision ([0019](0019-separate-authorization-from-booking-rules.md)).
- The first catalogue and built-in roles are drafted in the
  [authorization architecture](../architecture/authorization.md#permission-catalogue-draft).

## Consequences

- A new feature adds its permissions to the catalogue in the same change; the generated schema and
  catalogue endpoint pick them up.
- A custom role that holds a retired permission keeps working until that permission is removed in a
  later major release, with a release note.
- Built-in role changes reach every organisation at upgrade, so they are listed in the changelog.

## Constraints

- The catalogue wording needs review with real administrators before the first release.

## Verification

Planned:
- A test that every permission id matches the id pattern, is unique, and appears in the Cedar schema.
- A test that no built-in role references a deprecated permission.

## References

- [Authorization architecture](../architecture/authorization.md)
- [Jamf Pro: API roles and clients](https://learn.jamf.com/r/en-US/jamf-pro-documentation-current/API_Roles_and_Clients),
  [user accounts and groups](https://learn.jamf.com/r/en-US/jamf-pro-documentation-current/Jamf_Pro_User_Accounts_and_Groups)
- [Cedar: implementing roles](https://docs.cedarpolicy.com/bestpractices/bp-implementing-roles.html)
