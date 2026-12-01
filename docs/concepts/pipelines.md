# Pipelines

A pipeline is a chain: one source, any number of steps, one store, any number
of steps, one sender.

```ts
import { env } from "@health-samurai/interbox";
import { aidbox, fhirItems, skipUnchanged } from "@health-samurai/interbox/aidbox";
import { mllpSource, pipeline, postgresStore } from "@health-samurai/interbox/chain";
import { hl7v2Parser } from "@health-samurai/interbox/hl7v2";
import { v2ToFhir } from "../../mappers/v2-to-fhir/index.ts";

pipeline("adt")
  .source(mllpSource({ port: env("MLLP_PORT") }))
  .store(postgresStore({ codec: "text" }), { index: { patient_id: "btree" } })
  .step(hl7v2Parser())
  .step(v2ToFhir)
  .step(fhirItems())
  .step(skipUnchanged())
  .sender(aidbox({ url: env("AIDBOX_URL"), auth: { kind: "bearer", token: env("AIDBOX_TOKEN") } }));
```

`pipeline(name, options?)` declares the pipeline and registers it in one call. The calls
chained on it complete the declaration. The names in the examples below come
from `@health-samurai/interbox/chain`, except the HL7v2 helpers, from `/hl7v2`,
and the Aidbox ones, from `/aidbox`.

The `pipeline()` and `defineMapper` that the package root,
`@health-samurai/interbox`, exports are the 1.x DSL. A 2.0 engine runs only
the pipelines in `ChainRegistry`, and refuses to load a workspace that
registers a pipeline or a mapper through them, naming each one.

## The chain

`pipeline(name, { retention })` takes one option. `retention` is how long the
pipeline keeps its finished sender items, the records a
[pull sender](../guides/pull-queue.md)'s consumer has acked, and, for `read: "delivery"`,
its stored delivery files: a duration such as `"30d"` or `"12h"`, from `"1h"` to `"36500d"`,
or `"forever"`. It is `"7d"` when unset, and a value out of the range throws when
the pipeline is declared. Interbox stores the value at load, so a changed
`retention` applies at the next sweep. A pipeline removed from the workspace keeps
the retention it last declared, and one that never had a value stored gets 7 days. See [Units and state](units-and-state.md#items-fan-out-after-the-store).

| method | what it adds |
|---|---|
| `.source(source)` | where inputs come from: `mllpSource`, `webhookSource`, `fileDropSource` (see [Reading files from storage](../guides/reading-files/README.md)), your own `defineSource()` (see [Writing your own source](../guides/own-source.md)), or `fromPipeline` (see [Chaining pipelines with bridges](../guides/bridges.md)) |
| `.step(step)` | a step, before or after the store. Repeatable |
| `.store(postgresStore({ codec }), options?)` | the store, exactly once. See [The store](#the-store-and-its-options) |
| `.sender(sender)` | the sender, which ends the chain: `aidbox()`, your own `defineSender()`, `intoPipeline()`, or `pullSender()` (see [A queue consumers poll](../guides/pull-queue.md)) |
| `.webhook({ url, secret?, on })` | an event subscription, at any point of the chain. Repeatable. See [Webhooks](../guides/webhooks.md) |

The rules:

- **One source, one store, one sender, no branching.** Each call returns the
  next stage of the builder, and a builder that has already moved on refuses a
  second call: `p.step(a); p.step(b)` throws `pipeline branching is not
  supported`. A second destination is a second pipeline.
- **The chain must end in `.sender()`.** A pipeline without one stops the
  workspace from loading, with `pipeline "<name>" has no sender`.
- **Row types flow down the chain.** Each step's input type is the previous
  step's output, the store's codec must fit the rows that reach it, and the
  sender's item type must match the last step's output. A mismatch is a compile
  error at the call that breaks it.
- **Names are checked when declared.** A pipeline name uses lowercase Latin
  letters, digits and `-`, starts with a letter, and has at most 46
  characters. `engine` is reserved, and a name declared twice throws
  `duplicate pipeline name`.
- **The name is the pipeline's identity in storage.** The pipeline's tables are
  named after it. Renaming a pipeline starts it on new, empty tables. The old
  ones are kept and reported in the engine log as orphaned, never dropped.

## Steps

A step takes the rows as a `Batch` and returns a `Batch`:

```ts
type StepFn<A, B> = (rows: Batch<A>, ctx: StepContext) => Batch<B> | Promise<Batch<B>>;
```

Pass a function to `.step()`, or name it with `defineStep(name, fn)`. The name is
what a failure records as its step:

```ts
const tagProcessingId = defineStep("tag-processing-id", (msgs: Batch<HL7v2Message>) =>
  msgs.withAttrs((msg) => ({ processing_id: getComponent(findSegment(msg, "MSH")?.fields[11]) ?? "unknown" })),
);
```

A `Batch`
remembers which unit each row belongs to, so the engine knows which
unit to write attributes to, which unit an item belongs to, and which unit to
blame for a failure. A step changes rows only through the methods of its `Batch`, and
must return the `Batch` they made: a collection the step builds on its own
carries no units, and the engine refuses it.

A `Batch` is lazy. A method records what to do, and the engine pulls the rows
through the whole chain when it needs them. [Steps and batches](../reference/steps.md)
lists the methods, what each does before and after the store, how steps are
named, how a failure acts on a unit, and the attributes a step sets.

### Row context and step context

The step's second argument is its `StepContext`, one for the whole take or
input. A method's function gets a `RowContext`, which is its row's.

| | `StepContext` | `RowContext` |
|---|---|---|
| `translate(map, code)`, `translateFor(context, code)`, `conceptMapFor(context)` | yes | yes |
| `signal` | an `AbortSignal` fired at the work's deadline and when a stop's grace period ends | the same |
| `units.count(filter?)`, `units.find(query?)` | yes | yes |
| `lookup(handle)` | yes | yes |
| `files.open(file)` | yes | yes |
| `state(handle)` | yes | — |
| `sender.queued(keys)` | yes | — |
| `unit` | — | `{ id, attrs, createdAt }`, or `undefined` before the store |
| `source` | — | `{ id, pipeline, receivedAt }`, where `id` is the unit's id, or `undefined` before the store |
| `webhook(event, payload)` | — | yes: a custom event, see [Webhooks](../guides/webhooks.md) |

A row function that needs `state` or `sender.queued` uses the step's context,
which it closes over:

```ts
const seenControlIds = defineState<{ unit: string }>("seen-control-ids");

const markSeen = defineStep("mark-seen", (msgs: Batch<HL7v2Message>, ctx: StepContext) =>
  msgs.map((msg, rowCtx) => {
    const controlId = getComponent(findSegment(msg, "MSH")?.fields[10]);
    if (controlId !== undefined && rowCtx.unit !== undefined) {
      ctx.state(seenControlIds).set(controlId, { unit: String(rowCtx.unit.id) });
    }
    return msg;
  }),
);
```

[Steps, store and senders](stages.md) covers what each of these does, and
[Units and state](units-and-state.md) covers `ctx.units` and `ctx.state`.

## The store and its options

```ts
.store(postgresStore({ codec: "text" }), {
  index: { message_type: "btree", patient_id: "btree" },
  search: "trgm",
  batch: 100,
})
```

`postgresStore({ codec })` stores each unit's value in a table of the
pipeline's own. The codec says what the store holds: `"text"` a string,
`"json"` a JSON value, `"bytes"` a `Uint8Array`. The rows that reach the
store must fit it, or the chain does not compile. Why the store exists and what
it does is in [Steps, store and senders](stages.md#the-store).

| option | what it does |
|---|---|
| `index` | a `btree` index on each named attribute, on this pipeline's units only. The dashboard filters and facets on these attributes and no others, and `ctx.units` lookups by them read the index |
| `search` | `"trgm"`: a trigram index on the search text. The dashboard's free-text search needs it, and refuses a search on a pipeline that does not declare it |
| `batch` | how many stored units the steps after the store take at once. 100 by default |
| `ordered` | `true` maps one unit at a time, in stored order, for mapping that reads state earlier units wrote. `batch` must then be 1. See [The store](stages.md#the-store) |

The engine creates declared indexes when it loads the pipeline: in place on a
new pipeline, concurrently on one that already holds units. It never drops one,
so removing an attribute from `index` leaves its index in place.

## Registering pipelines

`ChainRegistry` holds every pipeline the workspace declares. The workspace
entry re-exports it, and the engine reads the pipelines from that export. See
[Pipeline authoring](../reference/index.md#pipeline-authoring).

To feed a pipeline from a system you write yourself, see
[Writing your own source](../guides/own-source.md). To hand one pipeline's items to
another, see [Chaining pipelines with bridges](../guides/bridges.md).
