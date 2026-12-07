# 0021: Enforce privacy rules and information barriers as guardrail policies no role can override

Status: Proposed

## Problem statement

Some promises spaceweave makes must hold whatever roles an organisation configures:
- nobody browses one person's presence;
- collaboration inference is never a report about a person;
- exports are aggregated unless they answer a subject access request;
- information-barrier constraints stay confidential.

If these depend on role design, one generous custom role breaks them.

## Context

- **Personal data:** "Raw presence is not browsable"; "Inference stays inside the allocation run";
  "Exports are aggregated or pseudonymised unless an export is a subject access response"
  ([personal data](../architecture/personal-data.md#design-choices-that-follow)).
- **Information barriers:** a hard keep-apart `ProximityConstraint` covers information barriers, and
  carries a reason ([domain model](../research/market/domain-model.md#space-rules--availability)).
- **Booking visibility:** a `Booking` series has a visibility.
- **Cedar:** a satisfied `forbid` overrides every `permit`
  ([authorization](https://docs.cedarpolicy.com/auth/authorization.html)).

## Options

### Option A: Rely on role design

**Cons**
- Any custom role can break a promise.

### Option B: Fixed `forbid` guardrails, plus duties kept apart in the built-in roles

**Pros**
- The promises hold whatever is configured.

**Cons**
- Some legitimate requests need a dedicated permission.

## Recommendation

Option B.

## Decision

Proposed, to be confirmed:
- **Guardrails are code-owned `forbid` policies:**
  - **raw presence:** nobody reads an `OccupancySignal` about one person; aggregates need `signal.view`
    or `utilisation.view`;
  - **collaboration inference:** no principal reads `CollaborationInferenceSignal` except the
    allocation job;
  - **personal exports:** only `export.personal`, with step-up, for subject access; every use is
    audited;
  - **sensitive proximity constraints:** visible or editable only with `proximity.sensitive.manage`;
    others see only their effect on a plan;
  - **private bookings:** shown as busy to anyone except the owner, their delegates and holders of
    `booking.view.details` there;
  - **inactive people**, **step-up**, the **assistant** and the **application ceiling**, as listed in
    [authorization](../architecture/authorization.md#guardrails).
- **Separation of duties:**
  - the privacy permissions (`retention.manage`, `legalhold.manage`, `export.personal`,
    `proximity.sensitive.manage`) sit in the Privacy officer role, not Organisation administrator;
  - nobody can assign a role to themselves.

## Consequences

- An organisation can't configure its way out of the DPIA's design choices.
- The DPIA can cite the guardrail policies as technical measures.

## Verification

Planned:
- Tests that every built-in role, a custom role holding every permission, and every channel are refused
  by each guardrail.

## References

- [Personal data and privacy](../architecture/personal-data.md)
- [Authorization: guardrails](../architecture/authorization.md#guardrails)
