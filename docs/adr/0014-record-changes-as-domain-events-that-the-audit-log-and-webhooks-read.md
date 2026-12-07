# 0014: Record changes as domain events that the audit log and webhooks read

Status: Accepted

## Problem statement

spaceweave has to tell administrators what happened. It also has to let customers and its own features
react when something happens. If those are two separate records, they disagree. If the record says only that
a row changed, auditors can't answer "who did what, to what, and why was it allowed?", and integrators have
nothing stable to build on. This record decides how changes are recorded and delivered.

## Context

### What spaceweave has to do

The [domain model](../research/market/domain-model.md#why-integration-and-history-are-split) already
expects three things:
- one `DomainEvent` stream that audit entries, webhook deliveries and vendor-push connectors all read;
- `WebhookSubscription`s with an event filter and Standard Webhooks signing;
- a `Delivery` per attempt that can be redelivered.

It also says: "Every state change writes a `DomainEvent` and an `AuditEntry` in the same transaction". Competitors
document the same shape: Officely's webhook endpoints subscribe to `<object>.*` or `*`, are signed per Standard
Webhooks and retry for about three days ([Officely research](../research/market/officely.md)).

### What the prototype has today

The prototype's audit log is one identity table with columns `at`, `actor`, `action`, `target` and a free-text
`detail`. It has four gaps:
- floor plan uploads, approvals, publishes and deletions leave no record;
- refused requests leave no record;
- there is no outcome, no before and after values, and no request id;
- nothing can subscribe to it.

### How established products do it

The research covered CloudTrail, Google Cloud audit logs, the Azure activity log, the Okta System Log, the
GitHub audit log, Stripe events, WorkOS, Kubernetes auditing, CloudEvents and OCSF. They fall into four designs:
- **Activity record:** Okta, WorkOS and GitHub write one structured record per change, with an actor, targets,
  an outcome, changed values (Okta's `changeDetails` {`from`, `to`}) and a readable message. Customers poll the
  log or stream it.
- **Domain events:** Stripe publishes typed events such as `invoice.created`, carrying the object and its
  `previous_attributes`, and delivers them to subscribed endpoints. It retries for up to three days, signs
  each delivery, and doesn't guarantee order. Azure Event Grid delivers resource write events the same way.
- **Request trail:** CloudTrail, Google Cloud and Kubernetes record every API call at the gateway: the
  operation, the resource, whether it was allowed and why, and the request and response. Capture is chosen by
  selectors or levels, and rules match on the recorded fields.
- **Event sourcing:** the events are the stored data, and current state is worked out from them.

Two findings hold across all of them. Delivery is at least once with no ordering guarantee, so receivers
deduplicate by event id. Tamper evidence is rare: of the products compared, only CloudTrail documents it, as a
chain of signed hourly digest files.

## Options

### Option A: Activity record

Each module writes one structured record per change or refusal. Integrations read the log through a cursor or
stream.

**Pros**
- The easiest log for an administrator to read.
- The smallest step from today's table.

**Cons**
- The compliance record becomes the integration contract. The record must never change, while integrations
  need versioned payloads.
- A change goes unrecorded if a developer forgets the call.

### Option B: Domain events, with the audit log as one reader

Each change publishes a typed, versioned event in the same transaction. The audit log, webhooks and internal
reactions all read that one stream.

**Pros**
- Triggers and the record of what happened come from the same thing, so they can't disagree.
- Event names describe what happened in product terms, and updates carry the previous values.
- An event exists if and only if its change committed.
- Matches the domain model and what competitors document.

**Cons**
- More moving parts: an outbox, a relay, schemas and delivery.
- Reads aren't recorded. Refusals are recorded only if the authorizer publishes them.
- A change goes unrecorded if a developer forgets to publish.

### Option C: Request trail at the authorizer

The gateway records every call once the authorizer has decided it. Rules match on the recorded fields.

**Pros**
- Complete by construction, including refusals and reads, with no work per feature.
- Reuses the operation names and resource names from the access work ([0013](0013-choose-between-the-zanzibar-azure-and-aws-models-for-granting-access.md)).

**Cons**
- Records say which API was called, not what it meant.
- Background work, such as a publish finishing or a time-bound grant expiring, isn't a call.
- Request and response bodies need redaction.

### Option D: Event-sourced history

Each group, policy, place and floor plan is stored as its stream of events.

**Pros**
- Exact history at any point in time.
- A change can't go unrecorded.

**Cons**
- Rewrites every module's storage, and handles schema changes over old events.
- Conflicts with erasure requests.
- Refusals aren't part of any entity's history.

### Keep the current approach

This isn't viable. The current table can't drive triggers and doesn't cover the product.

## Recommendation

**Option B.** The two needs are reacting to changes and a clear record of what happened, and B is the only
design built for both. A is mostly a subset of B, with a weaker contract for integrations. C answers "which
call was made" rather than "what happened". D costs a storage rewrite for history at any point in time, which
isn't a requirement yet.

The trade-off accepted is that reads aren't recorded. If auditors need a record of who viewed what, it will be
a separate, configurable access log, not part of the event stream.

## Decision

### The event

- Every committed change publishes exactly one event.
- The envelope uses CloudEvents 1.0 attribute names:
  - `specversion`;
  - `id`, which sorts by time;
  - `source`, the module (`/identity`, `/places`, `/floorplans`);
  - `type`;
  - `subject`, the resource's name;
  - `time`;
  - `data`.
- Extension attributes record:
  - `actor` (a user, token, sign-in provider or `system`);
  - `requestid`, which is also the correlation id;
  - `authmethod`;
  - `sourceip`.
- The stored event also has a `sequence`: its position in the stream, which only increases.
- **Types are named `spaceweave.<area>.<object>.<past-tense verb>.v<N>`**, for example
  `spaceweave.identity.group.member_removed.v1` and `spaceweave.floorplans.floor_plan.approved.v1`. An
  incompatible payload change is a new version. The old version stays published until subscribers move.
- An update's `data` carries `previous`, holding the prior values of only the fields that changed.
- **Events store ids, not names.** Names are resolved when the event is read, so a person's name isn't copied
  into every event.
- The event types are a catalogue owned by code. Each type has a description and a rendered sentence in
  product terms, such as "Sam Okafor removed Priya Shah from london-facilities", and the catalogue is served by
  the API.

### Writing and delivering

- **Transactional outbox.** The event is inserted in the same database transaction as the change. A relay
  reads the outbox in order and hands each event to subscribers. The relay may deliver an event more than once,
  so every subscriber deduplicates by `id`.
- A store that isn't transactional publishes immediately after its durable write. Each such gap is listed in
  the code and in the docs until that store moves to the database.
- **Refusals are events.** The authorizer publishes `spaceweave.identity.access.denied.v1` with:
  - the operation;
  - the resource;
  - the reason: no statement allowed it, an explicit deny, a guardrail, or a boundary, naming the policy when
    there is one.
- **Reads are not events.**
- **Readers of the one stream:**
  - The **audit log**: a filtered query over the stored events, by type, actor, resource and time.
  - **Internal reactions** registered in code.
  - **Webhook subscriptions.**

### Webhook subscriptions

- A subscription has a URL, filters, an enabled flag and a secret. A filter is an exact type, an
  `<area>.*`-style prefix, or `*`.
- **Deliveries are signed per Standard Webhooks:**
  - headers `webhook-id`, `webhook-timestamp` and `webhook-signature`;
  - the signature is an HMAC-SHA256 over `<id>.<timestamp>.<body>`.
- The secret is shown once. On rotation, the previous secret keeps signing alongside the new one for 24 hours.
- **Delivery is at least once with no ordering guarantee.**
  - Any 2xx response is success. Failures retry with exponential backoff for about three days.
  - An endpoint that has failed for three days is disabled, and that is itself an event.
  - Every attempt is recorded, and any delivery can be redelivered.
- Managing subscriptions and reading the stream are actions in the access catalogue, so policies can grant
  them like any other action.

### Implemented now, and planned

**Implemented now, in the prototype:**
- the envelope and the catalogue;
- the outbox and the relay;
- refusal events;
- the audit log view;
- webhook subscriptions with signing, retries and redelivery.

**Planned:**
- retention policies for events;
- export to customers' own stores in OCSF;
- tamper evidence by a signed, chained digest of the stream.

## Consequences

- **Easier:**
  - Integrations get a stable, versioned contract.
  - Features such as notifying reviewers or rebuilding tiles subscribe instead of being called inline.
  - The audit log covers every area that publishes.
- **Harder:**
  - Every new change must define and publish an event type. Review must check this, because nothing else will.
  - Subscribers must tolerate duplicates and events out of order.
- **Follow-up:**
  - A retention and erasure decision for events.
  - A decision on whether auditors need a log of reads.
  - Moving file-backed stores into the database, so they get transactional publishing.

## Constraints

- Ordering is only guaranteed within the outbox, not to subscribers.
- Webhook secrets are stored server-side so deliveries can be signed. They must be held like other
  credentials.
- Not yet confirmed:
  - event volume under real use;
  - the retention period customers expect. Vendors default to 90 to 400 days.

## Verification

- Prototype acceptance tests:
  - Removing a person from a group delivers a correctly signed `group.member_removed` event to a test
    receiver.
  - A refused approval publishes `access.denied`.
  - A failing receiver later gets the event redelivered.
  - An approved floor plan appears in the audit log.
- A unit test shows that a change that rolls back leaves no event.
- Planned: a check that every write operation in the access catalogue has at least one event type.

## References

- spaceweave [domain model: System Events & History](../research/market/domain-model.md#why-integration-and-history-are-split)
  and [Officely research](../research/market/officely.md)
- [0013: Choose between the Zanzibar, Azure and AWS models for granting access](0013-choose-between-the-zanzibar-azure-and-aws-models-for-granting-access.md)
- CloudEvents 1.0 specification: https://github.com/cloudevents/spec/blob/main/cloudevents/spec.md
- Standard Webhooks specification: https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md
- Transactional outbox: https://microservices.io/patterns/data/transactional-outbox.html
- Stripe event object: https://docs.stripe.com/api/events/object
- Stripe webhooks (retries, signatures, ordering): https://docs.stripe.com/webhooks
- Azure Event Grid delivery and retry: https://learn.microsoft.com/en-us/azure/event-grid/delivery-and-retry
- Okta System Log query: https://developer.okta.com/docs/reference/system-log-query/
- Okta event hooks: https://developer.okta.com/docs/concepts/event-hooks/
- GitHub audit log streaming: https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/streaming-the-audit-log-for-your-enterprise
- WorkOS audit log event: https://workos.com/docs/reference/audit-logs/event
- CloudTrail record contents: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html
- CloudTrail log file integrity validation: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html
- Google Cloud audit logs: https://docs.cloud.google.com/logging/docs/audit
- Kubernetes auditing: https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/
- OCSF API Activity: https://schema.ocsf.io/classes/api_activity
