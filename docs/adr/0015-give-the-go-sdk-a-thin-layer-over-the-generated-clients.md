# 0015: Give the Go SDK a thin layer over the generated clients

Status: Proposed

## Problem statement

spaceweave publishes a Go SDK for its product API and its operator API. Both are described in OpenAPI and their
clients are generated. Callers also need behaviour the generated code doesn't have:
- failures returned as Go errors;
- credentials;
- retries that don't repeat a write;
- paging;
- verifying webhook deliveries;
- not overloading the expensive parts of the service.

If each caller builds this, it is built differently each time. If the SDK wraps every operation by hand, the
wrappers drift from the spec and hide names the spec should own. This record decides what the generator owns,
what the hand-written SDK owns, and how the SDK treats standard and expensive calls.

## Context

### What the generator does and doesn't do

The prototype generates its clients with oapi-codegen v2.8 (`generate: {client: true, models: true}`).

**What it generates:**
- `Client`: one method per operation, returning `*http.Response`.
- `ClientWithResponses`: one `…WithResponse` method per operation, which decodes the body into one typed field
  per status and content type, such as `JSON200` and `ApplicationproblemJSON404`. Since v2.8 it also decodes
  declared response headers.
- Two extension points:
  - `WithHTTPClient` takes any `HttpRequestDoer`;
  - `WithRequestEditorFn` changes each request before it is sent.
- Naming comes from the spec's operationIds and schema names, adjusted with `x-go-name` and `name-normalizer`.
  Tags and operation ids can include or exclude operations.

**What it doesn't do, by design:**
- **Errors:** a non-2xx response is not a Go error. The caller checks the status.
- **Security schemes:** these are not applied to requests. The separate `securityprovider` package adds a fixed
  header through a request editor, with no refresh.
- **Retries:** none. The request for them (issue #1678) is open.
- **Pagination:** none. Go iterator clients (#1832) were closed as not planned.

The README says it does not aim to be an SDK-style client. The only way to change the shape of the client is
to replace its templates (`client.tmpl`, `client-with-responses.tmpl`) through `user-templates`.

### What the prototype built

**The prototype's `pkg/sdk` has two parts:**
- **A thin layer**, used by every call:
  - origin checks;
  - a token added in the transport;
  - GET retries that honour `Retry-After`;
  - RFC 9457 Problem errors.
- **About 110 one-line wrappers**, such as `decoded[RoleList](c.Operator.ListRoles(ctx))`, with a test that
  fails when an operation has none.

The wrappers are mechanical. Their only extra behaviour is the error check, and they hid a naming fault: the spec
still said "role" where the product says "group", and the wrapper renamed it instead of the spec being fixed.

### What other projects do

- **A common pattern among Go services that generate their clients:**
  - keep the generated packages public, mechanical and drift-checked;
  - add a small hand-written package for transport behaviour:
    - credentials;
    - idempotency keys;
    - retries on 429 and 503 with `Retry-After`;
    - typed errors from problem details;
    - cursor iteration;
  - don't add a method per operation.
- **Another pattern:** use the generated clients bare, and let callers attach request editors and decide per
  operation whether to retry.
- **SDK-style generators:**
  - ogen returns `(T, error)` and typed errors, but its server isn't a chi router.
  - openapi-generator's Go client returns `(T, *http.Response, error)` from a builder chain, runs on Java, and
    supports fewer auth flows.

### Calls don't all cost the same

Some operations cost far more than a plain read:
- converting an uploaded drawing;
- simulating a policy;
- working out a person's effective permissions;
- redelivering events.

Public APIs make that visible:
- GitHub has secondary rate limits for requests that cost more compute.
- Microsoft Graph charges identity requests in resource units of different weights.

The IETF `RateLimit` and `RateLimit-Policy` header fields let a server name the policy a request counted
against, and how long to wait.

## Options

### Option A: Bare generated clients

Callers use `pkg/client/api` and `pkg/client/operator` directly, with their own request editors, Doers and status
checks.

**Pros**
- Nothing to maintain beyond the spec.
- Callers keep full control of the transport.

**Cons**
- Every caller rebuilds auth, retries, error handling and paging, and some will retry writes or leak tokens on
  redirects.
- The cost of expensive calls is invisible to callers.

### Option B: A thin hand-written layer over the generated clients

The SDK exposes the generated `ClientWithResponses` and puts its behaviour in two places:
- the transport that every generated call passes through;
- a few helpers.

There are no per-operation methods.

**Pros**
- Behaviour that isn't per operation is written once, and applies to every operation, including new ones.
- Names, models and responses come only from the spec, so they can't drift.
- The hand-written code stays small enough to keep inside the coverage gate.

**Cons**
- Callers write one more line per call: the error check after `…WithResponse`.
- Callers see generated names, so naming mistakes in the spec are visible. That is intended, and is fixed in the
  spec.

### Option C: A hand-written method per operation

Today's prototype: each operation gets a method that returns `(*T, error)`.

**Pros**
- The most convenient call shape.

**Cons**
- About 110 methods that only call the generated client and check the status.
- Each new operation needs a wrapper, and a test to notice when one is missing.
- Wrappers rename things the spec should name.

### Option D: Per-operation methods generated from our own templates

Replace oapi-codegen's client templates so the generated methods return `(*T, error)`.

**Pros**
- The convenient call shape with no hand-written methods.

**Cons**
- The templates are a private copy of oapi-codegen internals, and break on its upgrades.
- Error and retry behaviour would still be hand-written, outside the templates.

### Option E: Change generator

Use ogen or openapi-generator for the clients.

**Pros**
- `(T, error)` and typed errors without templates.

**Cons**
- Two generators, or a server that is no longer chi.
- Neither does retries, idempotency or cost classes, so a thin layer is still needed.

## Recommendation

**Option B.** The behaviour callers need is the same for every operation, so it belongs in the transport and a
few helpers, not in a method per operation. A forces every caller to rebuild it. C and D spend most of their code
on call shape, which isn't where the risk is. E changes the server to save one line per call.

The trade-off accepted is the extra error-check line per call, and that generated names are visible, which keeps
the spec honest.

## Decision

![Go SDK layers](../architecture/diagrams/go-sdk-layers.drawio.svg)

### The spec and the generated packages own

- **Names.** operationIds and schema names use the product's terms, such as `listGroups` and `Group`. Go code
  never renames them. A spec test rejects retired terms, starting with "role".
- **Models, request builders and per-status responses**, including problem responses and declared headers.
- **Two extensions on each operation:**
  - `x-spaceweave-cost`: `standard` (the default) or `expensive`;
  - `x-spaceweave-idempotent: true` when a write may be repeated with the same `Idempotency-Key`.
- **The operation table.** It is generated from the spec, maps each operationId to its API, method, path, cost
  class and idempotency, and both the SDK and the gateway read it.
- **Public packages.** `pkg/client/api` and `pkg/client/operator` are public, drift-checked by
  `make verify-generate`, and outside the coverage gate. They can be used bare.

### The thin layer, `pkg/sdk`, owns

Every generated call goes through the SDK's transport, in this order.

1. **Scope.**
   - One client covers both APIs.
   - The base URL must be an origin, with no path, credentials, query or fragment.
   - Requests and redirects stay inside `/api/v1` or `/operator/v1` on that origin.
2. **Auth.**
   - A `TokenSource` supplies the bearer token for each request. `WithToken` is a fixed source, and a source that
     refreshes can be added later without changing callers.
   - The token is added in the transport, so retries and redirects carry it the same way, and it is never sent to
     another origin.
3. **Idempotency.**
   - For an operation the spec marks idempotent, the transport sends one `Idempotency-Key` for the logical call
     and reuses it on every attempt.
   - No other write is ever retried.
   - The `basedOn` concurrency check stays an ordinary generated parameter. A stale write comes back as a 409
     Problem, which matches `ErrConflict`.
4. **Cost class.**
   - The transport looks the request up in the operation table.
   - Expensive calls are limited per client: one in flight by default, configurable, with a longer timeout. The
     next expensive call waits in the client, and standard calls are never held.
5. **Retry.**
   - Retried: safe methods and idempotent writes, after a connection failure or a 429, 502, 503 or 504.
   - Waits use `Retry-After` when it is present, and otherwise jittered exponential backoff. Attempts are bounded
     and the context is honoured.
   - An expensive call is retried only after a 429 or 503 that carries `Retry-After`, never after a bare 5xx.
6. **The caller's `http.Client`**, whose own transport and timeout are kept.

**Helpers beside the transport:**
- **Errors.**
  - `sdk.Check(resp, body)` returns `*Problem` (RFC 9457) for any non-2xx response.
  - `errors.Is` matches `ErrUnauthorized`, `ErrForbidden`, `ErrNotFound`, `ErrConflict`, `ErrInvalid` (400 and 422)
    and `ErrRateLimited`.
  - A rate-limited Problem carries the bucket and the wait.
  - Transport and decode failures stay wrapped Go errors.
- **Pagination.** `sdk.Pages` turns any cursor list into an `iter.Seq2[T, error]`, and fails with `ErrPagination` if
  the server repeats a cursor.
- **Webhooks.** `VerifyWebhook` and `WebhookHandler` check Standard Webhooks signatures and timestamps, and accept
  either secret while one is being rotated.
- **Uploads.** Multipart helpers for floor plan files and brand assets, because the generated multipart bodies are
  awkward to build. No other request gets a helper.

### What the layer does not do

- No method per operation, and no renaming of generated names or copying of models.
- No validation of input on the client. The server's Problem response is the answer.
- No caching, logging or tracing of its own. The caller's `http.Client` is the hook for those.

### Standard and expensive calls

![Standard and expensive calls](../architecture/diagrams/go-sdk-cost-classes.drawio.svg)

- **Expensive operations.** An operation is expensive when one call does work far beyond a database read and
  write, or fans out. The first set:
  - uploading, attaching and converting floor plans;
  - the policy simulator;
  - effective permissions;
  - event redelivery.

  A new operation states its class in the spec, and review checks it.
- **The server.** It keeps a token bucket per principal and per class, and the expensive bucket is smaller. When a
  bucket is empty it answers 429 with:
  - a Problem;
  - `Retry-After`;
  - `RateLimit-Policy` and `RateLimit`, which name the bucket.

  The sizes are configuration, not part of the contract.
- **Documentation.** The API reference shows each operation's class, so integrators can plan batch work around it.

### Keeping it true

- `make verify-generate` fails when the generated packages or the operation table are stale.
- A spec test checks that every cost class is valid, and that no operationId or schema uses a retired term.
- **Limits on growth.**
  - A helper is added only for a concern in the lists above.
  - The hand-written layer stays under about 1,000 lines of non-test code. Passing that is a reason to revisit
    this record.

## Consequences

- **Easier:**
  - New operations work through the SDK with no SDK change.
  - Retries, auth and limits behave the same for every caller: the CLI, tests and integrators.
  - The spec's names are what callers see.
- **Harder:**
  - Each call needs `sdk.Check` after `…WithResponse`. Forgetting it is caught in review, and the response's
    typed fields are empty on failure, so the mistake shows quickly.
  - Each operation needs a cost class and an idempotency decision when it is designed.
- **Follow-up:**
  - A problem-type catalogue, so `errors.As` can match on problem `type`, not only status.
  - `Idempotency-Key` receipts on the server, so writes can be marked idempotent and retried.
  - A TypeScript client generated from the same bundle for the web app.

## Constraints

- Ordering and exactly-once behaviour are not promised. Only operations marked idempotent are retried after a
  write.
- The client-side limit on expensive calls protects the service only from well-behaved clients. The server's
  buckets are the real limit.
- The `RateLimit` header fields are still an IETF draft, so their exact syntax may change.

## Verification

- **Unit tests:**
  - The transport stops redirects that leave the origin.
  - The transport retries a GET on 503 with `Retry-After`, and does not retry a POST that isn't idempotent.
  - The transport reuses one `Idempotency-Key` across attempts.
  - The transport holds a second expensive call until the first ends.
- **Acceptance test:** a burst of policy simulations gets 429 with `RateLimit` headers, while standard reads keep
  succeeding.
- **Spec tests:** cost classes are valid, and the retired terms are gone.
- **Repository check:** no per-operation methods remain in `pkg/sdk`.

## References

- oapi-codegen, generating API clients: https://github.com/oapi-codegen/oapi-codegen#generating-api-clients
- oapi-codegen configuration schema (v2.8.2): https://github.com/oapi-codegen/oapi-codegen/blob/v2.8.2/configuration-schema.json
- oapi-codegen client templates: https://github.com/oapi-codegen/oapi-codegen/tree/v2.8.2/pkg/codegen/templates
- oapi-codegen security providers: https://github.com/oapi-codegen/oapi-codegen/tree/v2.8.2/pkg/securityprovider
- oapi-codegen issue #1678, retries in generated clients: https://github.com/oapi-codegen/oapi-codegen/issues/1678
- ogen: https://github.com/ogen-go/ogen
- openapi-generator Go client: https://openapi-generator.tech/docs/generators/go
- RFC 9457, Problem Details for HTTP APIs: https://www.rfc-editor.org/rfc/rfc9457
- RFC 9110, idempotent methods and `Retry-After`: https://www.rfc-editor.org/rfc/rfc9110#section-9.2.2
- IETF draft, the Idempotency-Key header field: https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/
- IETF draft, RateLimit header fields for HTTP: https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/
- GitHub REST API rate limits, including secondary limits: https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api
- Microsoft Graph throttling limits: https://learn.microsoft.com/en-us/graph/throttling-limits
- Standard Webhooks specification: https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md
- [0014: Record changes as domain events that the audit log and webhooks read](0014-record-changes-as-domain-events-that-the-audit-log-and-webhooks-read.md)
