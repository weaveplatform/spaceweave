# Architecture decision records

Each record states the problem, the context, the options with their pros and cons, the
recommendation and why, and the decision. Records are numbered and never renumbered. A
replaced decision is marked `Superseded` and links to the record that replaces it.

To write a new record, copy [0000-template.md](0000-template.md) to the next free number.

| # | Decision | Status |
|---|---|---|
| [0000](0000-template.md) | Template for new decision records | — |
| [0010](0010-own-desk-booking-and-release-instead-of-licensing-microsoft-places.md) | Own desk booking, check-in and release in spaceweave instead of licensing Microsoft Places | Accepted |
| [0011](0011-model-bookable-kinds-as-capability-compositions.md) | Model bookable kinds as registered compositions of capabilities over one base resource | Accepted |
| [0013](0013-decide-authorization-with-cedar-behind-one-authorizer.md) | Decide authorization with Cedar, through cedar-go, behind one authorizer | Accepted |
| [0014](0014-define-permissions-as-a-catalogue-and-roles-as-permission-sets.md) | Define permissions as a code-owned catalogue, and roles as named sets of permissions | Proposed |
| [0015](0015-scope-role-assignments-by-place-kind-and-audience.md) | Scope role assignments by place, kind and audience, cascading down the place tree | Proposed |
| [0016](0016-compile-role-assignments-into-cedar-policies-per-request.md) | Compile role assignments into Cedar policies for each request | Proposed |
| [0017](0017-only-organisation-administrators-manage-roles-and-assignments.md) | Only organisation administrators manage custom roles and role assignments | Accepted |
| [0018](0018-authorize-ownership-delegation-and-hosting-with-relationship-policies.md) | Authorize ownership, delegation, hosting and approval with code-owned relationship policies | Proposed |
| [0019](0019-separate-authorization-from-booking-rules.md) | Decide authorization before, and separately from, the booking rules engine | Proposed |
| [0020](0020-bound-non-human-principals-by-their-channel.md) | Bound scripts, devices, connectors and jobs by their channel, with fixed policies where roles don't fit | Proposed |
| [0021](0021-enforce-privacy-and-information-barriers-as-guardrail-policies.md) | Enforce privacy rules and information barriers as guardrail policies no role can override | Proposed |
