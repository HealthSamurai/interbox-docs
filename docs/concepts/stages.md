# Steps, store and senders

A pipeline is `source → steps → store → steps → sender`. The engine owns the
sources and runs everything. You write the steps, pick a store, and pick or
write a sender, each described below with what it may rely on.
[Pipelines](pipelines.md) covers the chain itself, and
[Steps and batches](../reference/steps.md#batch) the methods of a `Batch`.

## Steps

A step is a function from a `Batch` of rows to a `Batch`. Pass it to `.step()`
as it is, or give it a name with `defineStep`:

```ts
import { defineStep, type Batch } from "@health-samurai/interbox/chain";
import type { Resource } from "@health-samurai/interbox/fhir";
import type { HL7v2Message } from "@health-samurai/interbox/hl7v2";

export const v2ToFhir = defineStep("v2-to-fhir", (msgs: Batch<HL7v2Message>) =>
  msgs.flatMap((msg, ctx): Resource[] => toResources(msg, ctx)),
);
```

The name is what a unit that fails in this step records as its `error_step`.
The SDK's own steps are named the same way: `hl7v2Parser()` is
`hl7v2.parse`, `fhirItems()` is `aidbox.fhir-items`, and `skipUnchanged()` is
`aidbox.skip-unchanged`.

### Where a step runs

A pipeline runs on its own threads: a **source** thread that accepts inputs and
runs the steps before the store, a **segment** thread that runs the steps after
it, and a **sender** thread. A pipeline fed through a bridge has no source
thread, and one that ends in a bridge has no sender thread.

Webhook sources share one port, `INTERBOX_WEBHOOK_PORT`, so a webhook source's
thread binds none. One more thread per engine, `webhook-router`, runs when the
workspace declares a webhook source: it binds that port, checks each request's
method, path, secret and size, and hands the body to the source thread of the
pipeline the path belongs to. That thread runs the steps before the store and writes the
store, as any source thread does. The router runs no workspace code.

**Steps before the store** run on each input as it arrives, before the sending
side gets its answer:

- Their time counts against the input's deadline, 60 seconds, and against
  whatever the sending side waits for an answer before it resends. Keep I/O
  here short, with timeouts of its own.
- **They must be safe to run again.** If the engine stops before the input
  commits, nothing of it is kept: MLLP sends no answer, and the webhook source
  answers `500` or `503` (see
  [Sources](../reference/built-in-stages.md#sources-mllpsource-and-webhooksource)). The
  sending system resends, and the steps run again.
- **A failure is not stored.** A throw, a `notReady`, a deadline passed, or a
  row the store's codec cannot hold refuses the whole input: MLLP answers `AE`,
  the webhook source answers `500`, or `422` for an input error, and nothing of
  the input is kept. The
  engine counts these refusals per pipeline; see
  [Operating pipelines](../operate/operating.md).

**Steps after the store** run on a take of stored units, up to the store's
`batch` option, 100 by default:

- **The take's units run concurrently.** A step must not depend on the order
  of units within a take.
- **The take has 60 seconds.** At that deadline the engine fires `ctx.signal`,
  stops waiting, and counts an attempt for each unit of the take. From then on
  each of those units is taken on its own, so one slow unit cannot hold back
  its neighbours twice.
- **A failure acts on its unit.** A `domainError` ends the unit at `error`. Any
  other throw leaves it at the store to be tried again later. See
  [Errors](errors.md).
- **The results commit together.** Each unit's new status, attributes and
  items, the take's state writes and its custom events are written in one
  short transaction after the steps finish. No transaction is open while a
  step runs.

Use `.store(postgresStore({ codec: "json" }), { ordered: true })` when mapping
reads state written by earlier units. Interbox maps one unit at a time, with row
concurrency one, committing results and state before advancing.
An explicit `batch` must be `1`. Held, delayed, leased or staged inputs block later units. Retries
keep their place, and terminal errors allow progress.

Order follows stored unit IDs, not business timestamps. It applies to one pipeline
and does not make a step's external writes transactional. Other stores retain
parallel mapping.

### The step's context

A step gets a `StepContext` as its second argument, and each function passed to
a `Batch` method gets the `RowContext` of its row. The table of which context
has what is in [Pipelines](pipelines.md#row-context-and-step-context).

#### `ctx.translate`: terminology

`ctx.translate(map, code)` looks a code up in one of the workspace's concept
maps and answers the match, or `undefined`. `ctx.translateFor(context, code)`
does the same with the map bound to a sending application and facility, and
`ctx.conceptMapFor(context)` names that map. The engine loads the concept maps
from the workspace checkout into every source and segment thread, and the
running workers read a map changed in the checkout again. On a `clone`
deployment, when a map has a
[live edit](../operate/dashboard.md#approving-a-code) that acts, the workers
read the live edit in place of the map's file.

```ts
const LAB_CODES = "lab-codes";

const loincOf = defineStep("loinc-of", (codes: Batch<string>) =>
  codes.withAttrs(async (code, ctx) => ({ loinc: (await ctx.translate(LAB_CODES, code))?.targetCode ?? null })),
);
```

#### `ctx.unit` and `ctx.source`: the row's unit

After the store, a row's context names its unit: `ctx.unit` is
`{ id, attrs, createdAt }`, with `id` a `bigint`, and `ctx.source` is
`{ id, pipeline, receivedAt }`, with the unit's id as a string and its creation
time as an ISO string. Before the store there is no unit yet, and both are
`undefined`.

A resource that should point back at the unit it came from can take its id from
`provenanceId(unit)`, exported by `@health-samurai/interbox`:
`ib-<unit id>-<creation time in base-36 milliseconds>`. Pass it `ctx.unit`
once you have checked that it is not `undefined`, as the example in
[Step context](../reference/step-context.md#ctxsource-and-provenanceid) does. A Retry of the
unit gives the same id, so its Provenance is updated rather than duplicated.

#### `ctx.state` and `defineState`: pipeline state

State is a small key/value store for markers, cursors and caches. You declare a
namespace once, as a typed handle, and any step holding the handle reads and
writes it:

```ts
import { defineState } from "@health-samurai/interbox/chain";

const lastSeen = defineState<{ at: string }>("last-seen");

const markLastSeen = defineStep("mark-last-seen", (msgs: Batch<HL7v2Message>, ctx) =>
  msgs.map((msg) => {
    const patient = getComponent(findSegment(msg, "PID")?.fields[3]);
    if (patient !== undefined) ctx.state(lastSeen).set(patient, { at: new Date().toISOString() });
    return msg;
  }),
);
```

- `get(key)` answers the value or `null`. `get(keys)` answers a `Map` that
  leaves out the keys it did not find. `set` and `del` take one key or many.
- State belongs to the pipeline: each pipeline has its own copy of a
  namespace, and no pipeline sees another's.
- Writes are buffered and committed with the work they belong to: before the
  store, with the input; after it, with the take. A take abandoned at its
  deadline writes none of them. A take's writes are the take's, not one
  unit's: they are written even when the unit that made them fails.

A namespace name uses lowercase Latin letters, digits, `-` and `.`, and starts
with a letter. Names beginning `filedrop.` or `aidbox.` are reserved for the
state Interbox writes itself. See [Units and state](units-and-state.md) for the
rest.

#### `ctx.units`: other units of the pipeline

`ctx.units.count(filter)` and `ctx.units.find(query)` read the pipeline's own
units by attributes and status, for questions such as "the last messages for
this patient":

```ts
msgs.map(async (msg, ctx) => {
  const patient = getComponent(findSegment(msg, "PID")?.fields[3]) ?? "";
  const earlier = await ctx.units.find({ attrs: { patient_id: patient }, status: "sent", order: "newest", limit: 10 });
  return earlier.length === 0 ? markFirstVisit(msg) : msg;
});
```

Each attribute matches by string equality, and every condition must hold. `find`
answers at most `limit` units, 100 by default and 1000 at most, newest first
unless `order` is `"oldest"`. A lookup by an attribute the store declares in
`index` reads that index. Any other attribute scans the pipeline's units, and a
lookup per row is one query per row. See [Units and state](units-and-state.md).

#### `ctx.sender.queued`: what is waiting to be sent

`ctx.sender.queued(keys)` answers, for each of the keys that has an item
waiting in this pipeline's sender queue, the meta of its newest waiting
version. `skipUnchanged()` uses it to compare a resource with the version
already on its way.

#### `ctx.webhook`: custom events

A row function may raise an event of its own with
`ctx.webhook("custom:<name>", payload)`. It is written with its unit's result,
and dropped if the unit fails. See [Webhooks](../guides/webhooks.md).

#### `ctx.signal`

An `AbortSignal` the engine fires at the deadline of the work, and when a
stop's grace period ends: `INTERBOX_STOP_GRACE_MS` after the stop begins, 10
seconds by default (see [Updating the engine](../upgrade/updating.md)). Pass it to
anything slow, such as `fetch`.

External APIs are reached through systems declared with `defineSystem`, called
from steps on either side of the store. See [Systems](systems.md).

## The store

```ts
.store(postgresStore({ codec: "text" }))
```

The store is the one point in a pipeline where work becomes durable:

- **Units are created there.** Each row that reaches the store becomes a unit,
  status `received`, and its value is written to the pipeline's store table in
  the same transaction.
- **The sending side is answered after it commits.** For MLLP that commit is
  the `AA`; for the webhook source, the `200`. A failure before it leaves
  nothing behind, so the sending system's resend starts clean.
- **A unit's retries start from it.** An automatic retry of a unit whose step
  failed, and the operator's Retry, run the steps after the store again, on
  the stored value, with the current code. A sender that tries an item again
  sends the item as it was queued, without running the steps.
- **It keeps what it holds.** The store has no retention: it keeps every
  value, so a Retry always has its input. A pipeline's `retention` covers its
  finished sender items and stored delivery files, not the store.

A pipeline has exactly one store. Its table is `interbox.store__<pipeline>`,
with hyphens in the name turned into underscores, created by the engine when
it first loads the pipeline. The codec decides at compile time what may reach the
store and picks the column a value lives in: `"text"` for strings such as HL7v2
or CSV, `"json"` for JSON values, `"bytes"` for binary.

The stored value is the output of the last step before the store. Store the
raw input, as the template does, and a Retry after a parser fix parses the
original again. Store the parsed form, and the raw input is gone. A unit
skipped before the store has no stored value, and cannot be retried.

Changing the codec of a pipeline that already holds units fails those
units with `engine/codec_mismatch` when they are next taken, because their
values sit in another column.

The store's options (attribute indexes, the search index and the take size)
are in [Pipelines](pipelines.md#the-store-and-its-options).

## Senders

`.sender()` ends the chain with one of four things: the built-in `aidbox()`, a
sender of your own from `defineSender()`, `intoPipeline()`, which hands the
items to another pipeline (see [Chaining pipelines with bridges](../guides/bridges.md)), or
`pullSender()`, which keeps the newest version of each record for a consumer to
poll (see [A queue consumers poll](../guides/pull-queue.md)).

### From the steps to the sender

When a unit's steps finish, every row left becomes an **item** of that unit, in
the sender's queue, and the unit becomes `processed`, in the same transaction.
`withMeta` gives an item its `key`, its identity at the destination such as
`Patient/123`, and any other meta the sender reads. A unit with no item left
closes as `sent` at once.

The pipeline's sender thread then picks the items that are due, in the order
they became due, up to the sender's `batch`, and passes them to the sender's
`run` as **seeds**. Two rules hold for items that share a key:

- **Versions go out oldest first.** An item is not picked while an older item of
  the same key is waiting. Older means an earlier `order_at` of its unit (the
  event time a step set with `withOrder`, or else its database creation timestamp), then the lower
  unit id, then the lower item id.
- **One worker holds a key at a time.** The engine leases each seed's key while
  `run` works on it.

Sending waits for older unfinished mappings and staged outputs. Their destination
keys are still unknown, so one slow mapper can delay unrelated keys in its pipeline.
An abandoned claim blocks until lease expiry and retry or terminal failure. A unit
held by `notReady` does not hold others back. When it maps later, an item whose key
had a newer version sent while the unit was held is dropped with the kind
`engine/superseded`. An input committed late is not held, so it is still sent.
Dropping assumes each item carries its resource whole, as the newer version then
replaces it. A pipeline that builds one resource from several inputs, each giving
some of its fields, would lose a held input's fields: do not hold units there.

An input becomes accepted at transaction commit. Ordering covers committed, visible
inputs and queued outputs; IDs and creation timestamps do not record commit order.
An uncommitted smaller ID cannot block processing. If it commits after a newer value
was delivered, its older output may arrive last. Rejecting stale business events
requires source versions and a destination policy. ETags alone cannot do that.

Bridges (`intoPipeline` / `fromPipeline`) preserve `order_at`, origin and correlation.
They stage later outputs until older committed upstream mappings and copies finish,
while mapping can continue in parallel. This can delay independent keys in that chain.
Unrelated pipelines sharing a destination have no shared ordering guarantee.

Manual retries and backdated `withOrder` values order pending work only. They cannot
undo completed writes or prove that all older source events have arrived.

A declared sender is code and configuration: several pipelines may end in the
same sender value, and each still has its own queue, its own sender thread and
its own state.

### `defineSender`

```ts
import { defineSender, drainFifo, rejected, retry } from "@health-samurai/interbox/chain";

export const postJson = (url: string, deploymentId: string) =>
  defineSender<unknown>({
    id: "post-json",
    retryDelayMs: 10_000,
    run: (ctx, seeds) =>
      drainFifo(seeds, async (seed) => {
        const signal = AbortSignal.any([ctx.signal, AbortSignal.timeout(30_000)]);
        const res = await fetch(url, {
          method: "POST",
          headers: { "content-type": "application/json", "idempotency-key": `${deploymentId}:post-json:${seed.id}` },
          body: JSON.stringify(seed.payload),
          signal,
        });
        if (res.ok) return "sent";
        const message = `HTTP ${res.status}`;
        if (res.status >= 500) return retry({ kind: "sender/http_unavailable", message });
        return rejected({ kind: "sender/http_rejected", message });
      }),
  });
```

The destination must honor the idempotency key, recording it and applying its effect
in one transaction before acknowledging success. On duplicates, return the recorded
result without repeating the effect. An external effect needs the next system's
idempotency contract too.

`seed.id` survives retries and worker takeover. Use a stable deployment identifier
to avoid collisions across databases. A newly ingested resend has new IDs, so this
does not deduplicate input resent after a lost MLLP acknowledgement.

| option | default | what it sets |
|---|---|---|
| `id` | none | an optional name, kept in the pipeline's definition and checked like a pipeline name |
| `run(ctx, seeds)` | — | one delivery cycle: send the seeds and answer an outcome for each |
| `batch` | 100 | the most seeds one cycle gets |
| `maxRetries` | 10 | the `retry` outcome that brings an item to this many tries rejects it |
| `retryDelayMs` | 30 000 | the fixed delay before an item answered `retry` or `wait` is tried again |
| `runTimeoutMs` | 60 000 | how long one `run` may take |

`run` gets the seeds and a context:

- each seed has `id` (the item's id), `unitId`, `key`, `payload` (the row) and
  `meta`;
- `ctx.signal` fires at `runTimeoutMs` and when a stop's grace period ends;
- `ctx.items.oldest(keys)` takes the oldest waiting version of other keys, for
  a sender that sends related items together, and lists the keys another
  worker holds as `busy`;
- `ctx.items.after(keys)` gives the versions waiting after the one the run
  holds of each key, oldest first and at most 100 in all, for a sender that
  answers for them in the same cycle. It stops at the first version that may
  not go out yet, and gives nothing for a key the run does not hold. Answer
  them oldest first and stop at the first you do not finish: finishing a
  later version while an earlier one waits sends them out of order. An engine
  older than the SDK may not offer `after`, so check that it is defined;
- `ctx.state(handle)` reads and writes pipeline state, committed with the
  cycle's result.

`run` answers `{ items: [{ id, outcome }] }`, one entry per seed, and may
answer for the items `ctx.items` gave it too.
`drainFifo(seeds, send)` builds that answer for the common case: it sends the
seeds one at a time, in id order, and turns a throw from `send` into a `retry`
of kind `sender/send_failed`.

### Sender outcomes

| outcome | write it as | what the engine does |
|---|---|---|
| sent | `"sent"` | deletes the item. When none of the unit's items is left, the unit becomes `sent` |
| unchanged | `"unchanged"` | not sent, because the destination already holds this content: deletes the item as for `sent`, and adds 1 to the unit's `_skipped.unchanged` |
| retry | `retry({ kind, message })` | an error, such as a 5xx or a timeout: counts one try, and tries again after `retryDelayMs`. The try that reaches `maxRetries` rejects the item with this error |
| wait | `wait({ kind, message })` | not an error, such as a reference not at the destination yet: tries again after `retryDelayMs`, counting nothing and with no limit |
| rejected | `rejected({ kind, message })` | a permanent refusal: deletes the item and the unit's other waiting items that no worker holds, and ends the unit at `error` with `error_step` `sender`, the outcome's kind, and the message prefixed with the item's key |

What was delivered stays delivered. A Retry of a failed unit starts again from
the store. An item answered `retry` or `wait` whose unit has meanwhile reached
`error` or been deferred is dropped.

The engine also answers for `run` when it cannot:

| when | every affected seed gets |
|---|---|
| `run` throws | `retry`, kind `engine/run_failed` |
| `run` is still running at `runTimeoutMs` | `retry`, kind `engine/run_timeout`, and `ctx.signal` fires |
| a seed has no outcome in the answer | `retry`, kind `engine/no_outcome` |
| a seed has two outcomes | `retry`, kind `engine/duplicate_outcome` |
| an outcome is none of the five shapes above | `retry`, kind `engine/invalid_outcome` |

So return `rejected` for a refusal you know to be permanent instead of
throwing: a throw retries every seed of the cycle. The items waiting in each
pipeline's queue, and what each one waits for, are on the dashboard; see
[Operating pipelines](../operate/operating.md).

## The Aidbox sender

`aidbox()` from `@health-samurai/interbox/aidbox` writes FHIR resources to
Aidbox. It goes with two steps from the same module:

```ts
  .step(v2ToFhir)
  .step(fhirItems())
  .step(skipUnchanged())
  .sender(aidbox({ url: env("AIDBOX_URL"), auth: { kind: "basic", user: env("AIDBOX_CLIENT_ID", "root"), password: env("AIDBOX_CLIENT_SECRET") } }));
```

- `fhirItems()` gives each resource its item key, `Type/id`, the `Type/id`
  references it holds, and a hash of its content. `aidbox()` accepts only its
  output, so leaving it out is a compile error. Put it after every step that
  changes the resources. A resource with no `resourceType` or `id` fails its
  unit.
- `skipUnchanged()` skips, as `unchanged`, a resource identical to the
  newest version of its key already waiting to be sent, or, when none is
  waiting, to the version last delivered. It skips only when its unit is
  mapped alone: the take holds no other unit, no other unit of the pipeline
  waits to be mapped, and none created after it has items waiting to be sent.
  Otherwise the resource is queued, and the Aidbox sender leaves it out if it is
  identical to the version last delivered, counted the same way.

| option | default | |
|---|---|---|
| `url` | — | Aidbox's base URL; resources go to `<url>/fhir` |
| `auth` | — | `{ kind: "basic", user, password }` or `{ kind: "bearer", token }` |
| `id` | none | an optional name, as for `defineSender` |
| `batch` | 100 | seeds per cycle |
| `maxRetries` | 10 | tries before an item that keeps failing is rejected |
| `retryDelayMs` | 30 000 | delay before the next try |
| `runTimeoutMs` | 300 000 | how long one cycle may take |
| `validateFirst` | off | check the resources with `$validate` before sending them |
| `versionGuard` | off | write with version conditions so a late request cannot overwrite a newer value; needs read access ([Guarded Aidbox writes](../reference/built-in-stages.md#guarded-aidbox-writes)) |

`url` and the `auth` fields may be `env()` references. They are read as each
cycle starts, so an unset variable fails that cycle and retries its seeds.

### What one cycle does

1. **It takes each seed's references along.** For every `Type/id` a seed refers
   to that is also waiting in the queue, the oldest waiting version comes into
   the same cycle, and so on for what that refers to. A seed whose references
   reach a key another worker holds waits, with `sender/reference_busy`.
2. **It skips what Aidbox already has.** The sender keeps a fingerprint, the
   content hash, of every resource Aidbox accepted, in the pipeline's state.
   A resource whose hash matches is answered `unchanged` without a request, and
   so is each identical version of it waiting after it, up to the first that
   differs. One with a fingerprint is sent as `PATCH`, one without as `PUT`. To remove an element
   from a resource delivered before, map it as `null`: a `PATCH` removes it,
   and the first send, a `PUT`, drops nulls. A `PATCH` on a resource deleted
   in Aidbox is sent again at once as a `PUT`.
3. **It sends batch bundles.** It groups resources that refer to each other,
   and records the fingerprint of each resource Aidbox accepts.

Each entry of Aidbox's answer becomes the item's outcome:

| Aidbox answers | outcome | kind |
|---|---|---|
| `2xx` | sent | — |
| a reference to a resource it does not have | wait | `sender/reference_missing`, and the message names every missing reference |
| `409` with an edit conflict, or `412` | wait | `sender/edit_conflict` |
| `5xx` | retry | `sender/aidbox_unreachable` |
| any other refusal | rejected | `sender/aidbox_rejected` |

The message of a refusal lists every error Aidbox reported for the resource,
not only the first, each as `<path>: <diagnostics> [<codes>]`, where the codes
are Aidbox's issue type and schema, for example
`3 errors: Patient.gender: Invalid type for the field. Expected 'code', but got 'decimal' [invalid-type, schema-id:Patient]; Patient.foo: Unrecognized property 'foo' [unknown-key]; …`.
The list is cut at 2,000 characters, and then ends
`… and <n> more`. A resource waits for a missing reference only when every
error is a missing reference. One with another error as well is rejected, since
the reference arriving would not fix it.

A request that fails as a whole (a timeout, a network error, a redirect, a
`5xx`, `408`, `425` or `429`) answers `retry` with `sender/aidbox_unreachable` for its
items; any other `4xx`, such as `401`, answers `rejected` with
`sender/aidbox_rejected`. The requests after a failed one in the same group are
not sent, and their items wait with `sender/not_attempted`. With
`validateFirst`, a resource `$validate` rejects is rejected, with every error
`$validate` reported for it in the same form, and the other resources of its
unit wait with `sender/unit_rejected`.

A reference that Aidbox does not have yet only waits: the item is tried again
every `retryDelayMs` until the referenced resource arrives, counting nothing.
Such items keep their unit at `processed`. The dashboard's sender panel counts
the waiting items by kind, and a unit's page shows each item's last error,
whose message names every missing reference.

To send a resource again even though it did not change, forget its fingerprint
and retry the unit that produces it, using `forgetDelivered` and `retryUnits` (see
[Admin scripts](../operate/admin-scripts.md)).

Four environment variables tune the requests: `INTERBOX_AIDBOX_MAX_BODY_BYTES`
(8 MiB by default), `INTERBOX_AIDBOX_MAX_ENTRIES_PER_REQUEST`,
`INTERBOX_AIDBOX_CONCURRENCY` (4 by default) and
`INTERBOX_AIDBOX_REQUEST_TIMEOUT_MS` (none by default, and the cycle's deadline
still stops a request that hangs). A cycle's resources are split over up to
`INTERBOX_AIDBOX_CONCURRENCY` requests sent at the same time, about the same
size and at least 50 resources each where the cycle allows it. Resources joined
by a reference stay in order.
