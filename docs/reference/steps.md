# Steps and batches

```ts
import { defineStep, pipeline, postgresStore, skip, webhookSource } from "@health-samurai/interbox/chain";
import type { Batch } from "@health-samurai/interbox/chain";
```

A **step** is a function that takes a `Batch` of rows and returns a `Batch`. A
pipeline runs its steps in the order they are declared, on both sides of its
one `.store()`:

- **Before the store**, the steps run once for each input (an MLLP frame or an
  HTTP request body) inside the transaction that stores it, before the sending
  side is answered. Every row they produce becomes a unit at the store.
- **After the store**, the steps run on a *take*: up to the store's `batch`
  units (100 by default) taken together. Every row they produce becomes a
  sender item of its unit, or, through a bridge, a unit of the next pipeline.

See [Steps, store and senders](../concepts/stages.md) for the shape of a
pipeline, and [Units and state](../concepts/units-and-state.md) for what a unit
is and how it moves.

## `defineStep`

```ts
function defineStep<A, B>(name: string, fn: StepFn<A, B>): NamedStep<A, B>;

type StepFn<A, B> = (rows: Batch<A>, ctx: StepContext) => Batch<B> | Promise<Batch<B>>;

interface NamedStep<A, B> {
  readonly name: string;
  readonly fn: StepFn<A, B>;
}
```

`.step()` takes a `NamedStep` or a plain `StepFn`. The name is what a failed
unit records as its `error_step`, so the dashboard can say where it failed:

| you pass | the step's name |
|---|---|
| `defineStep("normalize", fn)` | `normalize` |
| a named function, `function normalize(rows) { … }`, or one assigned to a `const normalize` | `normalize` |
| an inline arrow function | its position among the pipeline's steps, counted from 1 across both sides of the store: `#3` |

A position shifts when steps are reordered, so name any step you will want to
find in an error.

```ts
const uppercase = defineStep("uppercase", (rows: Batch<string>) => rows.map((text) => text.toUpperCase()));

pipeline("lab")
  .source(webhookSource({ path: "/lab/results" }))
  .store(postgresStore({ codec: "text" }))
  .step(uppercase)
  .sender(toLab);
```

**A step returns the `Batch` that its own `Batch`'s methods made.** A `Batch`
remembers which unit each row belongs to, and only its methods keep that link.
Interbox refuses an array, or a `Batch` from another step's run, with
`a step must return the Batch that the methods of its own run's Batch made`.

**A throw from the step function itself**, as opposed to a throw from one row's
function, has no row to blame. Before the store it refuses the input. After the
store it fails every unit of the take, as a throw of the same kind would fail
one unit (see [Failures](#failures)).

A step's context, the second argument, is on [Step context](step-context.md).
The built-in sources and steps are on
[Built-in sources, steps and senders](built-in-stages.md).

## `Batch`

```ts
interface Batch<T> {
  map<U>(fn: (row: T, ctx: RowContext) => U | Promise<U>): Batch<U>;
  flatMap<U>(fn: (row: T, ctx: RowContext) => Children<U> | Promise<Children<U>>): Batch<U>;
  filter(fn: (row: T, ctx: RowContext) => boolean | Promise<boolean>): Batch<T>;
  skip(fn: (row: T, ctx: RowContext) => string | undefined | Promise<string | undefined>): Batch<T>;
  notReady(fn: (row: T, ctx: RowContext) => number | undefined | Promise<number | undefined>): Batch<T>;
  mapAll<U>(fn: (rows: T[], ctx: StepContext) => Promise<(U | Error)[]>): Batch<U>;
  withAttrs(fn: (row: T, ctx: RowContext) => Attrs | Promise<Attrs>): Batch<T>;
  withOrder(fn: (row: T, ctx: RowContext) => Date | Promise<Date>): Batch<T>;
  withSearchText(fn: (row: T, ctx: RowContext) => string | Promise<string>): Batch<T>;
  withMeta(fn: (row: T, ctx: RowContext) => ItemMeta | Promise<ItemMeta>): Batch<T>;
}

type Children<U> = Iterable<U | Skip> | AsyncIterable<U | Skip>;
type Attrs = Record<string, unknown>;
type ItemMeta = { key?: string } & Record<string, unknown>;
```

A method records what to do and runs nothing. The engine pulls the rows when
the step has returned:

- **Before the store, one row at a time.** A row passes every remaining step
  before the next one is read, so a file split by `flatMap` streams through
  without being held whole. Nothing runs in parallel inside one input.
- **After the store, method by method over the take.** Each method runs over
  all the take's rows, up to 16 at a time, before the next method starts. The
  order of units within a take is not defined.

| method | before the store | after the store |
|---|---|---|
| `map(fn)` | one row in, one out | the same |
| `flatMap(fn)` | each element becomes a unit of its own, inheriting the attrs, order and search text gathered so far | each element becomes an item of the row's unit |
| `filter(fn)` | `false` drops the row: no unit is written for it | `false` drops the row. A unit whose rows are all dropped closes `sent` with no item |
| `skip(fn)` | a reason drops the row and records a unit at `skipped`, with no stored value | a reason ends the unit at `skipped`. After a `flatMap` it drops only that item and counts it on the unit |
| `notReady(fn)` | not allowed: a number fails the input | a number of milliseconds leaves the unit at the store and takes it again after that delay, at least one second |
| `mapAll(fn)` | one call per part of up to 1000 rows | one call for all the take's rows that are still live, or, with `read: "delivery"`, one call per part of up to 1000 rows of the delivery |
| `withAttrs(fn)` | merged into the attrs of the unit the row becomes | merged into the attrs of the row's unit |
| `withOrder(fn)` | the unit's `order_at` | the same |
| `withSearchText(fn)` | the unit's `search_text` | the same |
| `withMeta(fn)` | has no effect | the item's `key`, and the rest of its meta |

Every function may be `async`; `mapAll`'s must return a `Promise`.

`undefined` from `skip`'s or `notReady`'s function keeps the row as it is. Any
other answer from `notReady`'s function must be a number of milliseconds from 0
to `MAX_NOT_READY_MS`, 24 hours (see [Not ready](step-context.md#not-ready)). A negative, `NaN`, infinite or longer delay, or
a value that is not a number, throws.

### `skip()` elements in a `flatMap`

```ts
function skip(reason: string, attrs?: Attrs): Skip;
```

A `flatMap` may yield `skip(reason, attrs)` in place of a row. Before the
store it records a skipped unit carrying the parent's attrs with `attrs` merged
over them. One bad line of a file then skips that line, and the rest of the
file is stored:

```ts
const lines = defineStep("lines", (files: Batch<string>) =>
  files.flatMap(function* (file) {
    for (const [n, line] of file.split("\n").entries()) {
      if (line.trim() === "") continue;
      try {
        yield JSON.parse(line) as Record<string, unknown>;
      } catch {
        yield skip("bad json", { line: String(n + 1) });
      }
    }
  }),
);
```

After the store a `skip()` element is an item skip, counted on its unit. Item
skips, and the reason of a unit skipped whole, are written into the unit's
attrs under `_skipped`, as `{ "<reason>": <count> }`.

### Attrs, order and search text

- **Attrs merge shallowly.** A key you set replaces the value an earlier step
  set for it.
- **Rows of one unit share its attrs.** After a `flatMap` split, two items
  setting the same key leave the last value. Set unit attrs before the split.
- **Attrs are shown in the dashboard.** Record identifiers, not names or other
  PHI you do not want on screen.
- **Attrs are untyped.** A misspelled attr name compiles, and a filter on it
  finds nothing. Filters compare an attr as text, so give a filtered attr a
  string value.
- **When they are written.** Before the store, with the unit. After the store,
  when the unit leaves the store as `processed`, `sent`, `skipped` or `error`.
  A unit that waits, or that failed and will be tried again, keeps the attrs it
  had at the store, and every take of it starts from them. A unit that ends at
  `error` keeps the attrs its steps set before the failure, on its last
  attempt. When Postgres cannot store those attrs, for example a value too long
  for an `index` declared on it, the unit keeps the attrs it had at the store
  and still records the step's failure. A unit that ran past its deadline until
  its attempts ended keeps the attrs it had at the store.
- **A waiting unit says so.** A unit held by `notReady`, or by a thrown
  `NotReady`, records the hold on its queue row, beside the wait, as
  `notReady: { reason?, attrs? }`. The dashboard shows what the unit waits for.
  `reason` is the `NotReady`'s message when one was thrown, cut to 1024
  characters. `attrs` holds the attrs its steps set or changed before the hold,
  left out when one of them cannot be stored. The hold is not in the unit's
  attrs, so steps never see it. It is cleared when the unit fails in a way that
  may pass or its lease expires, and it goes when the unit closes or fails.
- **`withOrder`** sets the time of the event the unit records. Without it a
  unit's `order_at` is the time it was created. It orders the queued versions
  of one resource, see [Units and state](../concepts/units-and-state.md).
- **`withSearchText`** sets the text the dashboard's search reads. It is
  searchable only in a pipeline that declares `search: "trgm"` on its store.

### `withMeta` and item keys

`withMeta` gives an item what its sender reads. `key` is the item's identity at
the destination, such as `Patient/123`. The engine keeps it in a column of its
own, never sends two versions of one key at once, and sends them in order. The
rest of the meta is stored beside the item. For Aidbox, `fhirItems()` writes it
for you.

### `mapAll`

Use `mapAll` for one call that covers many rows, such as a bulk request to a
service. It gets the rows' values and the step's `StepContext`, and returns one
result per row, in the same order.

- An `Error` in a row's place fails only that row's unit (after the store) or
  the input (before the store).
- A throw, or a result whose length differs from the rows', fails every unit in
  the call after the store, and the input before it.

### Failures

A failure acts on the row's unit. After the store:

| what happens | the unit |
|---|---|
| a row function throws a `domainError` | ends at `error` at once, with the error's kind |
| it lets through a system's error, from a call on a `defineSystem` handle | ends at `error` at once with the kind when that is `system/…_rejected` or one of its variants. When it is `system/…_unreachable`, counts a failed attempt as in the next row |
| it throws `NotReady` | waits as `notReady` does and counts no attempt, see [Not ready](step-context.md#not-ready) |
| it throws anything else | counts a failed attempt, stays at the store, and is taken again 4 seconds after the first failed attempt, then 8, 16 and 32 seconds after the next three |
| the take runs past its deadline | counts a failed attempt the same way, and is taken alone from then on |

A fifth failed attempt ends the unit at `error`, with `engine/attempts_exhausted`
after a throw and `engine/step_timeout` after a deadline. The message of
`engine/attempts_exhausted` is the last error's, after its kind when it had one,
such as `system/epic_unreachable: …`.

Every retry, automatic or from the dashboard, starts at the store and runs every
step after it again on the stored value. An automatic retry also starts with
the attrs the unit had at the store. A retry of a unit at `error` starts with
the attrs its failed attempt left, except `_skipped`, which the retry clears.
Keys the new run sets overwrite them, and keys it does not set stay. A unit at
`error` records the step that failed in `error_step`. See
[Errors](../concepts/errors.md) for `domainError` and its kinds.

Before the store there is no unit to fail. Any throw, a `domainError`
included, refuses the whole input: nothing of it is stored, MLLP answers `AE`
and HTTP answers `500`, and the sending side retries. A step that knows the
input can never pass throws `domainError("input", kind, message)`: a webhook
source answers it `422`, so the sending system stops resending it (see
[`webhookSource`](built-in-stages.md#webhooksource)). A `skip` is not a
failure. It records a skipped unit, and the engine answers the input as stored.

To count or time the work of a step, see
[Custom telemetry](step-context.md#custom-telemetry-definesignal-and-telemetryctx). A retry runs
the row functions again, so their counters count every attempt.

### Deadlines

| work | deadline | when it passes |
|---|---|---|
| the steps before the store, for one input | 60 seconds | `ctx.signal` fires, and the input is refused and rolled back |
| the steps after the store, for one take | 60 seconds from the start of the take | `ctx.signal` fires, the engine stops waiting for the steps, and every unit of the take counts a failed attempt |

`ctx.signal` also fires when a stop's grace period ends. Pass it to anything
that can take long, such as a `fetch`, so abandoned work stops. A late result of
abandoned work is discarded.
