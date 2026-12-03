# The dashboard

The dashboard is where you watch a running engine: each pipeline's live rates,
queues and errors, its units and their values, its sources, the engine
instances, and the codes that units wait on to be mapped. The actions that
change units (Retry, Defer, deleting waiting items) and pausing a pipeline are
in [Operating pipelines](operating.md).

**Dashboard** is the home page and **Sources** shows the pipelines' sources. The
sidebar lists **Pipelines** and **Instances**. **Reference** is one entry for the
HL7v2 and C-CDA references, with a switch between the two in the page header.
**Code mappings** lists the codes the pipelines' units wait on.
**Units** and **Unit** open from the Pipelines page, the Dashboard and the
Sources page. **Repository** shows the workspace, its branches and the last
publish: see [The workspace](../deploy/workspace.md#what-the-dashboard-may-do).

A page that refreshes gives up on a read that has no answer within 20 seconds,
or within two of its refresh intervals when that is longer, and shows it as a
read that failed until a later one succeeds.

## Dashboard

The 2.0 home covers every pipeline. Its live rates refresh every second, its
counts every 10 seconds, and its top error kinds every minute:

| part | what it shows |
|---|---|
| Received, Processed, Sent | one tile each: the units per second that were created, moved on from `received`, and reached `sent`, labelled `units/s`, each averaged over the last 5 seconds. Processed also gives the sender items queued per second, and Sent the items delivered per second, labelled `items/s` |
| Error rate | the units at `error` as a percent of all units, of every status, summed over the pipelines that were counted, with a note such as `1 pipeline not counted` saying how many were left out (see below) |
| Throughput | the last 60 seconds, one point a second, in four lines labelled inbound, mapped, sent and errors: the three rates of the tiles, and the units that reached `error` per second |
| Queue depths | the units at `received`, `processed`, `sent` and `error` now, from the same totals, each as a count and a bar that fills at 50,000 |
| Top error kinds · 24h | the most frequent `error_kind`s among the units at `error` created in the last 24 hours, one row per pipeline and kind. A row opens its pipeline's units at `error` of that kind created in those same 24 hours, so the list matches the count. The row of units with no kind opens all the units at `error` instead, as no filter selects a missing kind. **All pipelines** opens the Pipelines page, which gives every pipeline's errors and error kinds side by side |
| System health | Postgres, Aidbox, the engine, naming any stage that is not running or crashed in the last 5 minutes, code mapping coverage, and the workspace |

Each tile also draws its last 60 seconds and gives the change from the first
half of that minute to the second. On Error rate both are of the units that
reached `error` per second, not of the percent.

- **The rates count units as the engine moves them.** Each stage of a pipeline
  counts a unit once the transaction that moved it commits, and the counts of
  every engine instance are summed:
  - **Received**: the units ingest created, at `received` or `skipped`, and the
    units a bridge created in the pipeline it feeds;
  - **Processed**: the units whose steps closed them out of `received`, to
    `processed`, `skipped` or `sent`, or on through a bridge. A unit that fails
    counts as an error instead. Its `items/s` is the sender items those units
    queued;
  - **Sent**: the units that reached `sent`, whether the sender closed them,
    they had nothing to send, or a bridge passed them on. Its `items/s` is the
    items the sender delivered;
  - **errors**, the chart's fourth line and Error rate's sparkline: the units
    that reached `error`, from a step or from the sender. A unit counts once
    however many of its items were rejected.

  Nothing is counted for a `notReady()`, an item answered `wait`, or a failure
  that is retried, until the retries run out and the unit reaches `error`. Nor
  are an operator's Retry, Defer and item deletion: the API makes those moves,
  and only the engine counts.
- **The rates keep no history.** Each engine holds the last few minutes of its
  counts in memory and writes them every second. Anything that restarts the
  pipeline workers (an engine restart, a reload after a new commit, or a worker
  restarted after a crash) starts them from zero, and the chart fills again over
  its minute. When the rates cannot be read, the three rate tiles read `—` and
  say `live rates unavailable`, and the chart and the sparklines stay empty until
  the rates can be read again.
- **Error rate and the queue depths count every unit, so they cost a full
  count.** Each pipeline's units are counted in full at most once every 15
  seconds, so a total can be that old when it is shown. Interbox gives up a
  pipeline's count after 2 seconds and does not try it again for a minute, and
  it gives up all the counts together after half the request's time budget,
  `INTERBOX_API_READ_TIMEOUT_MS`. The rest of the page still loads. Both then
  add up the pipelines that were counted and say how many were not, such as
  `1 pipeline not counted`, and read `—` only when none was.
- **Each pipeline counts its own units.** An input a bridge passes on becomes a
  unit in each pipeline it reaches, so the rates, the error rate and the queue
  depths count it once per pipeline.
- When Postgres cannot be reached, System health reads Postgres and the
  engine down and the mapping coverage unknown.
- When the workspace location cannot be resolved, such as a `file://` URL
  with a host (`file://./workspace`), the Workspace row reads misconfigured and
  gives the reason. The other rows are unaffected.

## Pipelines

One row per pipeline. Its run status and its graph refresh every 5 seconds, the
other columns every 10 seconds:

| column | what it shows |
|---|---|
| pipeline | its run status, `running`, `degraded` or `stopped`, then its name |
| last 5 min | a graph of the units received per second over the last 5 minutes, with the units that reached `error` per second drawn over it in the error colour, and the received rate now beside it, such as `2.0/s`. Hovering the graph gives the run status and both rates now |
| created in last 24 h, by status | the units created in the last 24 hours, counted by the status each is at now |
| queued | units resting at the store, waiting to be taken or being worked on |
| errors, all time | units at `error` now, of any age. It exceeds the `error` count in the 24-hour column when errors older than 24 hours are still waiting for a retry or a defer |
| sender items | items waiting in the sender queue |
| error kinds, last 24 h | the most frequent `error_kind` among the units at `error` created in the last 24 hours, with its count and how many other kinds there are; hovering the cell lists the kinds with their counts, up to 50 |
| refused at ingest | inputs refused before the store, with the last reason and its time (see [Refused inputs](operating.md#refused-inputs)) |

- **The run status comes from the engine instances' heartbeats.** A pipeline
  runs as up to three stages, `chain-source:`, `chain-segment:` and
  `chain-sender:` followed by its name. A pipeline fed by another through a
  bridge has no source stage, and one that bridges on into another has no sender
  stage. Only fresh, licensed instances count, as
  [Engine instances](operating.md#engine-instances) explains:
  - `running`: every instance that runs any of the pipeline's stages runs all of
    them, each `running`;
  - `degraded`: an instance has one of its stages `starting`, in `backoff` or
    `exited`, runs some of its stages but not all, or, for a pipeline with a
    webhook source, cannot bind the webhook port;
  - `stopped`: no instance runs any of its stages, because the engine is
    stopped, parked after a failed load or not licensed, or because the
    pipeline is [parked](../deploy/workspace.md#parked-pipelines). A parked pipeline
    also shows `Parked, not running` and its error under its name.
- **The graph comes from the engine's live counters**, the ones behind the
  Dashboard's rates, drawn as one point per 5 seconds. A pipeline fed by a
  bridge counts as received the units the bridge created in it. Like the
  Dashboard's rates, the graph keeps no history: anything that restarts the
  pipeline workers (an engine restart, a reload after a new commit, or a worker
  restarted after a crash) starts them from zero, and the graph fills again over
  its 5 minutes.
- When the live status cannot be read, the row shows no status and its graph
  reads `—` until it can be read again.

**Units** opens the pipeline's units. **Sender** opens its sender backlog under
the table, refreshed every 5 seconds:

| field | what it counts |
|---|---|
| Items | every item in the queue |
| not tried yet | items no send has tried |
| waiting | items whose last try answered `wait`, which counts no error, such as a reference not yet at the destination |
| retrying | items whose last try was an error, which counts toward the sender's retry limit |
| Oldest waiting since | when the oldest waiting item was queued |
| Next try at | the earliest next try still to come |

Below them the items are grouped by outcome and kind, such as
`wait · sender/reference_missing`, so you can see what a backlog waits for.

## Units

The units of one pipeline, newest first, 50 at a time. The newest page refreshes
every 4 seconds. Loading older pages with **Load more** pauses that until you go
**Back to live**. When a refresh fails, the list keeps the rows it last read and
says what time they are from and why the refresh failed, and the field counts
do the same, until a refresh succeeds.

- The field list counts the units by `status`, `error_kind`, `error_step`
  and each attr the store declares in `index`. Click a value to filter by it,
  and negate a filter to exclude it. The counts come from the newest 10,000
  matching units, and say so when they reach that.
- Search appears when the store declares `search: "trgm"`. It finds units
  whose search text contains every word typed. Each word needs at least three
  letters or digits.
- The time window bounds the units by when they were created.
- **The address keeps the view.** The filters, the search, the time window, the
  bounds of a `created_at` or `order_at` chip and the similar-error filter are
  in the page's address, so opening that address again opens the list the same
  way. A chip read back from the address is labelled with its bounds. A link
  from the Dashboard's top error kinds sets the `created_at` bounds to the 24
  hours its count covers, with the time window at All.
- Click a row to expand it in place:
  - its error, if it has one. An error that carries a FHIR `OperationOutcome`
    shows its diagnostics under the request that failed, with the whole message
    one click away;
  - its fields as chips. Click `status`, `error_kind`, `error_step` or a declared
    attr to filter by its value. The `created_at` and `order_at` chips filter to
    within 1, 5 or 30 minutes of the unit's own time, or to before or after it;
  - the first 20 lines of its value, loaded when the row opens. JSON is shown
    indented, and a value over 1 MiB or stored as bytes is shown by its size.
    When the store declares a search index, clicking a token of an HL7v2 value
    adds it to the search, or takes it out again, and so does selecting text
    in it;
  - **Code mapping** on a unit that failed on an unmapped observation code, as
    on the Unit page.
- **Similar errors.** The `~ error_message` chip of an expanded unit at
  `error` keeps the units at `error` whose message is at least 50% similar to
  it, as trigram similarity rates it over the first 512 characters of each
  message. It applies together with every other filter. It looks only among the
  newest 5,000 units at `error` in the time range, and when there are more, the
  list says that older matches are not listed.
- The row menu offers **Retry** and **Defer** when the unit can take them,
  **Open details**, **Filter to this patient** when the store declares
  `patient_id` in `index`, **Filter to this sender** when it declares
  `sending_facility`, and **Copy unit id**.
- **Selecting.** Click a row's checkbox to select it. Shift-click another to
  select every row between the two, or drag over the checkboxes to select, or
  unselect, every row you pass.
- **Retry** and **Defer** act on the selected units. Each appears when at least
  one selected unit can take it. The rows that moved flash, and the result says
  how many units moved and lists those left unchanged by reason (see
  [Operator actions](operating.md#operator-actions)).
- **Ask assistant** appears beside Retry and Defer while the assistant is closed.
  The selected units go to the assistant as their id, pipeline, status,
  `error_kind` and `message_type` attr, never their value or error message.
- **Columns** chooses which columns show. **Views** offers All, Errors and
  Deferred, and **Save** keeps the current filters, search, time chips and
  similar-error filter as a view of your own. Both are kept per pipeline, in
  your browser only.

## Unit

One unit, opened from the Units page or by id, in one inspector: a top bar,
the unit's error under it, and tabs.

The top bar names the unit, such as `Unit #1042`, then gives its status and
type, its patient, MRN, sender and creation time, each when it is known, and
its actions. Its back and close buttons return to the pipeline's Units page:
to the list the unit was opened from, with its filters, search, time window,
time chips and similar-error filter, or to the whole list for a unit opened any
other way.

- **Type** is an HL7v2 message's MSH-9 type and trigger event, such as
  `ADT^A01`. Any other unit, and an HL7v2 message with an empty MSH-9, takes
  its `message_type` attr, joined to its `event_type` attr with `^` when it has
  one.
- **Patient** is PID-5's given and family name, and **sender** the first
  component of MSH-4, both read from an HL7v2 value's text. **MRN** is the
  first component of PID-3, or else the `patient_id` attr.
- **Code mapping** appears on a unit that failed on an unmapped observation
  code, and opens that code's concept map on the
  [Code mappings](#code-mappings) page at that code.
- **Reprocess** runs Retry and **Defer** runs Defer (see
  [Operator actions](operating.md#operator-actions)), each when the unit's status allows it.

**Ask assistant**, in the page header, opens the assistant with this unit as
its context, shared as on the Units page. **Refresh** reads the unit again.

A unit that holds an error shows it in a strip under the top bar: at `error`,
and at `deferred`, which keeps the error it was deferred at. It names the
`error_kind` and `error_step`, and gives the message. The result of Reprocess,
Defer or an item deletion appears in the same strip.

- An Aidbox rejection is shown as its status line and the diagnostics of
  its issues, each once. **raw response** opens the whole message as stored.
- An unmapped observation code (`code/unmapped_observation_code`) names the
  code, its display and system, and the concept map.
- Any other error is shown as its message.

The tabs, in this order:

| tab | what it shows |
|---|---|
| the value's own | for an HL7v2 message, **Raw HL7v2** and **Parsed**; for a C-CDA document, **Sections**, **Document** and **XML**; for other XML, **XML**; for JSON, **Message**. Any other value gets **Raw** (see below) |
| FHIR resources | the FHIR resources the unit's sender items carry, a `resourceType` in their payload, both the items still waiting and the finished ones: the resources grouped by type in item order, from the first 500 waiting and the first 500 finished items by id. Each says it is waiting to be sent, or how it finished and when. Pick one for its summary and, where its body is kept, its JSON. A payload over 1 MiB gives no JSON. The tab is locked while there are none, and says why |
| Details | the cards below: the unit's fields, its queue state, its sender items and its lineage |

The value's own tabs follow what it holds. A value over 1 MiB gets **Raw**,
whatever it holds.

- An HL7v2 message, text that starts `MSH|`. **Raw HL7v2** shows its
  segments, each field with its spec, its table's meaning and the spec
  warnings; **Parsed** shows the parsed value with its TypeScript accessor.
- JSON, a `json` value or text holding a JSON object or array. **Message**
  shows it pretty-printed.
- A C-CDA document, XML whose root is a `ClinicalDocument` in the
  namespace `urn:hl7-org:v3`. **Sections** lists the header fields, each with
  the path a reader takes it by, and the sections. A section shows its
  narrative and its entries: every clinical statement with the name of its
  template, its code or value, its time and its status. Pick a statement for
  its XPath, its templates, the narrative text it refers to and its source.
  **Document** shows the narrative of every section as a reader sees it:
  tables, lists with their numbering, captions and emphasis. Text a revision
  deleted is struck out. A link is shown as text and an image by its name and
  caption; the page loads neither. An element the page does not know is shown
  as its text, and a note above the narrative names it and the line it is on.
  The template names come from the C-CDA definitions the package ships, the
  ones **Reference** shows.
- Other XML, text that starts with a tag, an XML declaration, a comment or
  a DOCTYPE. **XML** switches between two views of the value. **Tree** shows
  the elements and their attributes. Pick an element for its XPath, the
  `namespaces` a reader needs for that path, and its source. **Raw** shows the
  text with line numbers, and marks the lines of the element picked in the
  tree and the line a `parse/not_xml` error names. A value that is not
  well-formed, or that the engine failed with `parse/not_xml` or
  `parse/resource_limit`, opens on **Raw**. A C-CDA document has this tab as
  well.
- Anything else gets **Raw**: the stored value, a `bytes` value as the
  start of its base64, and a value over 1 MiB as its size only.

A path uses the prefix `h` for `urn:hl7-org:v3`, `sdtc` for
`urn:hl7-org:sdtc` and `xsi` for the XML Schema instance namespace, and for
any other namespace the prefix the document declares.

On a statement the page runs three checks: a reference that points at nothing
in the narrative, an id that several statements of the document share, and a
period that ends before it starts. They do not validate the document against
C-CDA.

The FHIR resources come from the unit's sender items, the waiting ones and a
record of the finished ones. A waiting item shows its JSON. Once the
sender is done with an item, the record of it shows how it finished:

- `sent`: a summary, its type, id and when it was sent, and no JSON, as the
  body of a sent resource is not kept. **Open it in Aidbox** links to the
  resource in Aidbox, when its id or its key names it and Aidbox's address is
  one your browser can reach.
- `rejected`: its JSON as it was, and the reason as an error, its kind and
  message. An item is rejected by the sender, and this is the only finished
  item whose body is kept.
- `dropped`: a summary and no JSON, and the reason as an error, its kind and
  message. An item is dropped when its unit was rejected or deferred before it
  was sent. Its body is not kept: the unit's stored value still holds the input
  it came from, and Reprocess sends the unit again.
- `deleted`: a summary and no JSON, and a plain note, not an error, that an
  operator action deleted it (deleting waiting items, Reprocess or Defer),
  with the reason recorded, if any.

An item listed as waiting that has finished by the time you pick it is shown
as finished.

Finished items are kept for the pipeline's `retention`, `"7d"` by default, and
then purged. It takes from `"1h"` to `"36500d"`, and `"forever"` keeps them for
good (see [Pipelines](../concepts/pipelines.md#the-chain)). A unit at `sent` or `error`
with no item left says that no record of its resources is kept any more: they
were purged after the retention period, or it never had any. When the items
cannot be read the tab says so, and when the inspector itself cannot load it
asks you to reload the page.

The cards of the Details tab:

| card | what it shows |
|---|---|
| Unit | pipeline, created, order at, updated, error step and kind, origin unit, correlation, and every attr |
| Queue | while the unit rests at the store, its failed attempts and when it may be taken next; otherwise "Not in the queue" |
| Sender items | the first 100 of the unit's waiting items and their total, each with its key, `order_at`, tries, next try, the older version of its key it waits behind, and its last error. Open an item for its payload and meta; one that has finished since the list was read shows how and when it finished, its reason, and its payload where it is kept |
| Lineage | the units that share this unit's correlation id, across pipelines: the first 50 by id, and the total |

On a unit at `processed`, the Sender items card offers **Delete selected** and
**Delete all waiting items**.

## Sources

A tree of the pipelines' sources, in the order of the Pipelines page, each
followed by its senders, refreshed every 10 seconds. A source's row shows its
kind (`mllp` or `webhook` for a pipeline that listens, `file-drop` for one
that polls a feed, `bridge` for one fed by `fromPipeline()`), its address, feed
or upstream, how many senders its breakdown lists
(see below), and its health:

| health | when |
|---|---|
| up | a fresh instance runs its source stage, or reports a bridge, which has no source stage of its own |
| down | fresh instances report it, but none of them runs it: each is `starting`, `backoff` or `exited` |
| unreported | no fresh instance reports it |

Collapse a source to hide its senders. Selecting a source, or one of its
senders, opens the source's detail. With a sender selected, its Status mix and
Volume are that sender's own:

| part | what it shows |
|---|---|
| Kind | `mllp`, `webhook`, `file-drop` or `bridge` |
| Format | `HL7v2` for an MLLP source, MLLP being HL7v2's framing, or for one whose store declares the `message_type` and `event_type` attrs `hl7v2Parser()` sets; otherwise `—` |
| Listens on / Polls / Fed from | the host and port the source listens on, and a webhook source's path, the feed a file-drop source polls, or the pipeline a bridge is fed from |
| Instances | each fresh instance that runs the source, with the state of its source stage (`starting`, `running`, `backoff`, `exited`). A bridge's instances carry no state |
| Refused at ingest | the same line as on the Pipelines page (see [Refused inputs](operating.md#refused-inputs)) |
| Status mix | the units created in the last 24 hours, counted by the status each is at now, and each status's share of them |
| Volume | of those units: the total, those created in the last minute and the last hour, and those at `error`. **Last received** is when the pipeline's newest unit was created, however old |
| Senders | the sender breakdown, below |

The address is the source's configuration with its `env()` values resolved. A
webhook source takes no host and listens on every interface, shown as `[::]`,
on the port `INTERBOX_WEBHOOK_PORT` sets, followed by its path:
`[::]:3002/vendor-a/response`. While that port cannot be bound, every webhook
source shows `backoff` with the error on each instance, and the engine's log
names the port, the webhook pipelines and the error.

A file-drop feed is shown as `sftp://host:port/dir`, `file:///dir`, `s3://bucket/prefix`,
`gs://bucket/prefix` or `azure://account/container/prefix`, with no user name,
endpoint or region. No secret is shown. **Units** opens the pipeline's units.

The sender breakdown appears for a pipeline whose store declares a `btree`
index on `sending_facility` in `index`, and only for such a pipeline. It lists the
50 senders with the most units created in the last 24 hours, busiest first,
and says so when there are more. The sender count in the page header then
reads "top". Each sender has the same counts as the source, and is `active`
with a unit in the last minute, `recent` with one in the last hour, and `idle`
otherwise. Units with no `sending_facility` count under **(not set)**.
**Units** on a sender opens the pipeline's units filtered to that sender.

A source's volume or sender breakdown that cannot be counted in time is shown as
not counted, never as zero: its figures read `—` and say `not counted in time`,
its tree row reads `— snd`, and the page header says some senders were not
counted. When the indexes a pipeline's store declares cannot be read in time
either, its breakdown is shown as not counted too, whether or not it declares
one on `sending_facility`.

Until the volume has loaded, and while its latest read is failing, the detail
shows it the same way: the
Status mix and the Volume read `—`, and Senders says the breakdown has not
loaded. A failed read also says `not read: the latest read failed`, and the
page header says `volume unavailable`.

**Simulate ingest** sends messages to an MLLP source the way a sender would, and
shows the ACK each one got. Paste them, or add or drop files. A line starting
`MSH|` starts a new message, and blank lines are dropped. Up to 100 messages and
4 MiB in all go in one request. They are framed one at a time over one
connection, each waiting up to 10 seconds for its ACK. A message answered `AE`
or `AR` shows the ACK's text. When the connection fails or an ACK does not come,
that message shows the reason and the messages after it are not sent.

The connection is made from the API to the address the source's instance
reports, never to one given in the request, and only ever over the loopback,
so the API must run on the same host as the engine:

| the source is bound to | the API connects to |
|---|---|
| a wildcard address: `0.0.0.0`, `::` (also written `::0` or in full), or an empty host | `127.0.0.1` |
| a loopback address: anything in `127.0.0.0/8`, or `::1` | that address, as written |
| `localhost` | the first loopback address the name resolves to on the API's host; if it resolves to none, nothing, and the request answers `400` |
| anything else, such as a network address or another host name | nothing: the request answers `400` |

A port outside 1 to 65535, `0` included, also answers `400`, and so does a
webhook, file-drop or bridge source: a webhook's secret never leaves the
engine, and a file-drop or bridge source listens on nothing. A source whose instance does not report it
`running` answers `409`: try again once it runs. A refused request sends
nothing.

Who may simulate follows the login. With it on, that is a signed-in dashboard
session. With `INTERBOX_AUTH_ENABLED=false` it is anyone who can reach the
dashboard, within the Host allowlist and cross-site rules that stay on (see
[Turning it off](../secure/dashboard-access.md#turning-it-off)). A service token cannot
simulate either way. Each API process runs at most four simulations at once,
each ending within about a minute of starting; another answers `429` until one
ends.

The messages are ingested like any other, so they become real units. Each
simulation request that gets past the login and the cross-site checks writes
an audit line to the API's log, whether it was answered, refused, aborted or
failed. It records the session's short reference (none with the login off),
the route, the client's `agent` and `forwardedFor` when it sends them, and
under `simulation` the pipeline, how many messages and bytes, the outcome, the
HTTP status (`499` when the client went away) and how many messages were
answered `AA`, `AE`, `AR` or not at all. A refused or failed request adds its
reason. The line never holds a message or an ACK's text:

```json
{"at":"2026-10-01T12:00:00.000Z","audit":"source-simulated",
 "route":"POST /api/pipelines/adt-feed/source/test","session":"3f9a1c2e",
 "simulation":{"pipeline":"adt-feed","outcome":"exchanged","status":200,
  "messages":3,"bytes":1536,"acks":{"AA":2,"AE":1,"AR":0,"none":0}}}
```

## Instances

One row per engine instance seen in the last hour, fresh ones first, refreshed
every 5 seconds: its id, whether it is fresh or stale, its version, whether it
is licensed, when it was last seen and started, its stages by state
(`starting`, `running`, `backoff`, `exited`), the inputs it refused, and its
reload error. See [Engine instances](operating.md#engine-instances) for what these mean.

## Code mappings

The concept maps under `src/terminology/concept-maps/` in the build the
replica runs, with the [live edits](#approving-a-code) laid over them, and the
codes the pipelines' units wait on, refreshed every 4 seconds. A map a live
edit deletes stays listed, tagged *deleted*, so its live edit can still be
discarded or settled. A unit waits on a code when a step failed it with
`domainError("code", "unmapped_observation_code", …)` and a message laid out as

```text
unmapped code "<code>" (<display>) · system <system> · map <concept map id>
```

where `(<display>)` may be left out and `(none)` stands for no system, such as
`unmapped code "NA" (SODIUM) · system (none) · map hl7v2-lab-hosp-observation-code-loinc`.

- The queue lists each code once per concept map, with its display and
  how many units wait on it: the units at `error` of that kind whose message
  names it, from every pipeline, counted together. A code the map already holds
  is not listed, nor is a message laid out any other way, nor a unit at
  `deferred`. `GET /api/unmapped-codes` answers the same list, and adds when
  the first of those units was created and, as `pipeline:<name>` origins, how
  many wait in each pipeline.
- Each pipeline is read within 2 seconds, and all of them within the
  request's budget, `INTERBOX_API_READ_TIMEOUT_MS`. A pipeline whose units take
  longer, or that is reached once the budget is spent, is left out of that
  refresh, and the others are still listed.
- **A sender is named only by the map.** The page labels a concept map with its
  title, or else with the part of its id between `hl7v2-` and the mapping type,
  so `hl7v2-lab-hosp-observation-code-loinc` reads *Lab Hosp*. The step builds
  that id from the sending application and facility, and the page shows neither
  on its own.
- A map no file holds yet reads *no file yet* where the others show how
  many codes they map. It is listed only because units wait on its codes, and
  approving one of them creates the map.
- **The page counts the live edits git does not hold yet.** Above the list of
  maps it shows how many maps carry one and the age of the oldest: the time
  since its map first differed from git, which a later write to the same edit
  does not reset. A [landed](#live-edits-and-new-builds) edit is not counted.

### Approving a code

Approve gives a waiting code its target. What it writes depends on the
workspace's [mode](../deploy/workspace.md#clone-or-worktree).

- **In `clone` mode, Approve acts at once on every replica as a live edit.**
  The workspace service stores the concept map with that code's target in
  PostgreSQL, and every replica lays the stored live edits over the concept
  maps of the build it runs. A step before the store and a step after it both
  read the result, and a live edit for a code the build's map already holds
  replaces that entry. Approve publishes no
  build and answers once the edit is stored. Each replica hears of the edit
  through a PostgreSQL notification and also checks for new live edits every
  `INTERBOX_WORKSPACE_POLL_MS`, so a replica that missed the notification
  catches up. With that set to `0` only the notification carries it. When the
  map would not load with the edit, for example with an unknown equivalence,
  Approve answers `422` with the loader's reason and stores nothing.
- **A live edit is not in git.** The repository keeps the maps it had, and
  another environment does not see the edit until you
  [push it to git](#pushing-live-edits-to-git), merge the change and deploy it
  there.
- **In `worktree` mode, Approve writes the code's target into the concept
  map's file**, and creates the file when the map has none yet, with no
  `useContext`: a step finds the map by its id. When the map would not load
  with the code, Approve answers `422` with the loader's reason and writes
  nothing. Steps read concept maps from the build they run, so Approve then
  publishes the workspace and waits up to 30 seconds for the active replica to
  run that build. Then it retries, in every pipeline, every unit at `error`
  whose message names that map and that code, as
  [Retry](operating.md#retry-and-defer) does and in runs of 1000, and says how
  many it re-queued. Each run takes only the units still at `error` on that
  code when it starts, so a unit another retry has moved on is not sent again.
- **When Approve fails after writing the file**, the mapping stays written. If
  the workspace does not publish, or the active replica does not run the build
  within 30 seconds, Approve answers `409`, the code stays in the queue and
  Approve retries no unit. The active replica
  [retries the waiting units](#retrying-the-waiting-units) once it runs a build
  with the mapping. If Approve fails while retrying, for example when it cannot
  read the units within the budget, the code leaves the queue, but units not
  yet retried stay at `error`. Find them on the pipeline's Units page by
  `error_kind` `code/unmapped_observation_code` and retry them there.
- **The assistant suggests, a person approves.** In `clone` mode, the
  workspace service stores an approval sent with the dashboard assistant's
  credential, as `interbox assistant errors resolve` sends it, as a
  **suggested edit**, which does not act: translations stay as they were and
  the units waiting on the code stay at `error`. The queue shows the suggested
  target marked *suggested*, `GET /api/unmapped-codes` carries it as the
  code's `suggestion`, and `GET /api/concept-maps/<id>/entries` lists it as a
  row with `suggestion: true`. When a person approves that code, with the
  suggested target or another, the approval is an ordinary live edit: the
  workspace service removes the suggestion, and the active replica
  [retries the waiting units](#retrying-the-waiting-units). The workspace
  service also removes a suggestion when it makes a build of
  `INTERBOX_WORKSPACE_GIT_REF` current whose map, with the live edits laid
  over it, already maps the code or marks it `unmatched`. A build of another
  branch removes none. In `worktree` mode
  the assistant's approval writes the file as a person's does. With sign-in
  off (`INTERBOX_AUTH_ENABLED=false`) the assistant gets no credential of its
  own, so in either mode its approval acts at once, as a person's does (see
  [Turning it off](../secure/dashboard-access.md#turning-it-off)).

### Live edits and new builds

A live edit holds the whole map until git has it. While it is stored, the
changes a later build makes to that map do not act. Each live edit keeps the
map as the build had it when you made the edit, its *base*. When the workspace
service makes a new build current, it compares every live edit with that
build's map, as FHIR JSON with the order of keys, the order of each group's
elements and `meta` left out:

- **Landed.** Git holds every change the live edit made, alone or with changes
  of its own: merging the base, the live edit and the build's map entry by
  entry and top-level field by field gives the build's map. A build's map
  equal to the live edit is the simplest case. The landed edit takes the
  build's map as its content. An edit that still carries the link of a
  [push](#pushing-live-edits-to-git) git does not hold does not land, even
  when the build's map equals it, and keeps acting until a later push forgets
  that link.
- **Active.** The build's map still equals the base: the live edit stays and
  keeps acting.
- **Diverged.** Git changed the map since the edit but does not hold every
  change the edit made, or changed an entry or field the edit changed to
  another value. The live edit keeps acting, so a deploy never switches a
  mapping on its own, and the page marks the map *diverged* until you
  [settle it](#settling-a-live-edit).

Once an edit has landed:

- **The workspace service removes it once every running replica runs that
  build.** Until then every replica keeps laying the edit, which changes
  nothing on a replica that runs the build, so a replica still on an older
  build, or one that refuses the new build, keeps the edit's value, and git's
  own changes to that map act there too.
- **A landed edit never turns diverged.** A build made current in the
  meantime whose map still equals it keeps it waiting, now for that build.
  One whose map differs, a further change in git or a rollback, removes the
  live edit at once, without marking the map *diverged*, and git's map acts on
  every replica that runs that build.
- **Only the configured branch lands an edit.** An edit lands, and the
  workspace service removes a landed edit, only while it runs the branch it is
  configured with (`INTERBOX_WORKSPACE_GIT_REF`), and only when that map's file
  loads. A build of
  [another branch](../deploy/workspace.md#switching-the-branch-an-environment-runs)
  removes nothing. It clears a landed edit's mark instead, and the edit acts
  over that build's maps until a build of the configured branch holds it
  again.

A live edit that no longer loads is *suspended*:

- **The build's map acts instead.** When the map with the live edit no longer
  loads with a build's maps, for example because another map now claims its
  sender, every replica runs the build's map, leaves the edit out and logs an
  error. The workspace service marks the edit *suspended* with the loader's
  reason. A live edit that acts keeps its sender over a suspended
  one, so a suspended edit never stops another from acting.
- **Each later build tries it again.** The workspace service judges the live
  edits against each later build the same way: it lays the live edits that
  act first, then the suspended ones one at a time, the earliest edited
  first. A suspended edit acts again once it loads with that build's maps and
  the live edits that act. It loses the *suspended* mark, and the workspace
  service compares it with the build's map as above.
- **Some writes try it again at once.** Take git, Discard and a
  [whole-map edit or delete](#editing-a-map) run the same pass against the
  current build as they write, so a suspended edit whose sender that write
  freed acts again at once, without waiting for a build.
- **Approve and entry deletes refuse it.** Approve or an entry delete on a map
  whose live edit is suspended, a suggested code included, answers `409` with
  the reason. The assistant's suggestion for that map is still stored. Discard
  removes the edit, and the build's map acts. A whole-map edit of that map
  that loads makes it act at once.

### Settling a live edit

**Keep**, **Take git** and **Discard** on the Code mappings page settle a live
edit:

| action | takes | does |
|---|---|---|
| Keep | a diverged map only, and answers `409` for any other | leaves the live edit acting and takes the build's map as its new base, which clears the *diverged* mark. The live edit gets a new `version` |
| Take git | a diverged map only, and answers `409` for any other | removes the live edit: the build's map acts, and the active replica retries the units waiting on a code that map resolves, as for an approved code |
| Discard | any live edit, whatever its mark | removes the live edit, and the build's map acts |

- **A previewed branch takes no writes.** While the current build is of
  another branch than `INTERBOX_WORKSPACE_GIT_REF`, the workspace service
  answers `409` to every write a person makes on the page: Approve, adding,
  editing or deleting an entry, saving a map, deleting a map, and Keep. A
  previewed branch's map must not become a live edit's map or the base the
  next push merges against. Take git, Discard and Push to git work during a
  preview.
- **Any replica reads the live edits.** `GET /api/concept-maps/live-edits`
  lists the maps with a live edit, each with its mark (`active`, `diverged` or
  `suspended`), the reason a suspended edit does not act, `pushConflict` (why
  the last push to git left the map out, or `null`), who made the edit and
  when, when its map first differed from git (`createdAt`), and whether it
  has landed (`landed`). `GET /api/concept-maps/<id>/live-edit` adds the live
  edit's map as `live` with its `version`, and the map of the current build as
  `git` with its `gitVersion`, whichever build the answering replica runs: the
  build the workspace service judges the marks against and Keep and Take git
  check. The replica reads both from PostgreSQL. When the current build's file
  for the map is not valid JSON or not shaped as a ConceptMap, for example
  with a `group`, `element` or `target` that is not a list of objects, `git`
  is `null` and `gitError` carries the loader's reason. Keep and Take git
  then answer `422`, and Discard settles the map.
- **Each names what you read.** It sends the live edit's `version`, and Keep
  and Take git also send `gitVersion`, which identifies the map from git the
  read showed. When the live edit changed since, or for Keep and Take git the
  current build holds another map, the answer is `409` saying the map changed
  and to reload it: reload, look again and decide again. Without `version`, or
  Keep or Take git without `gitVersion`, the answer is `400`.
- **The routes.** `POST /api/concept-maps/<id>/keep`, `/take-git` and
  `/discard` take `{ "version": …, "gitVersion": … }` as that read returned
  them, go to the workspace service, answer `404` for a map with no live edit,
  and refuse the dashboard assistant's credential.
- **Each writes an audit line** to the workspace service's log
  (`live-edit-kept`, `live-edit-git-taken`, `live-edit-discarded`) with the map
  as `conceptMap` and the signed-in user's name as `by`.

### Retrying the waiting units

A unit that ends at `error` records the build and the live edits its steps
read. The active replica retries the units waiting on an approved code:

- **On each new build and each newer live edit.** Each time the active replica
  starts processing a build, and each time it sees newer live edits, it
  retries the units at `error` of kind `code/unmapped_observation_code`, in
  every pipeline it runs, that recorded another build or older live edits and
  whose code the maps it now runs resolve. It retries them as
  [Retry](operating.md#retry-and-defer) does, in runs of 1000. One pass runs
  at a time and reads at most 10 runs; the next pass goes on where it stopped,
  or from the first unit once the maps move again.
- **A second pass follows.** A second pass runs 70 seconds after the last new
  build or newer live edit, from the first unit, for units that were still
  running against the older maps. 70 seconds is the term of a unit's lease
  under the default unit timeout: 60 seconds, plus 10 seconds of grace. Each
  new build or newer live edit within those 70 seconds starts the wait again.
- **A failed pass runs again.** A pass that fails, for example on a statement
  that runs longer than 10 seconds, runs again after a delay that grows to at
  most 5 minutes.
- **Some units are left for you.** The active replica leaves at `error`, for
  you to retry, a unit that failed against the maps it runs now, and a unit
  that recorded nothing: one that ended at `error` before the deployment ran
  this version, or that the
  [1.x import](../upgrade/from-1x.md#what-moves-and-what-does-not) brought in
  at `error`. Its message may have been sent again from its source
  since, and a retry could then deliver it twice, so retry such a unit
  yourself on the pipeline's Units page; once its code resolves,
  `interbox assistant errors triage` lists it with a `retry` command.

### Editing a map

You edit a map one entry at a time, or as a whole. In `clone` mode every edit
is a live edit, as Approve is. In `worktree` mode the workspace service writes
it to the map's file. The routes go to the workspace service and refuse the
dashboard assistant's credential, except `POST …/entries`, which stores the
assistant's write as a suggested edit.

- **You write an entry without a version.**
  `POST /api/concept-maps/<id>/entries` takes `sourceCode`, `targetCode`,
  `targetSystem`, the displays, `equivalence` (any FHIR R4 value) and
  `comment`, and applies them to the current map. With
  `"equivalence": "unmatched"` it takes no `targetCode`: the entry records
  that the code has no target, with the reason in `comment`. The assistant's
  credential must still name a `targetCode`. In `clone` mode a person's write
  answers `409` while the current build is of a
  [previewed branch](#settling-a-live-edit).
- **Empty fields remove what the map held.** An empty `sourceDisplay` removes
  the code's display, and a write without one keeps it, so clearing **Source
  display** in the entry form removes it. The written target carries only the
  `targetDisplay` and `comment` the write names, so a **Target display** or
  **Comment** left empty is removed.
- **A map holds a code in one group only.** The target system picks the
  group, or creates it. Without one, and for an `unmatched` entry, a code the
  map holds stays in its group, and a new code goes to the map's only group,
  or else to the LOINC group, which Interbox creates when the map has none.
  Writing a code the map holds replaces only the first target of its element,
  and its other targets and fields stay. A code written into another group
  keeps its element's fields, with the written target as its only target.
- **`DELETE /api/concept-maps/<id>/entries/<code>`** removes the code from
  every group of the map, and the map's suggested edit for that code. It
  answers `404` naming the map and the code when the map has no entry for it,
  and `409` when the map's live edit is suspended or, in `clone` mode, the
  current build is of a previewed branch.
- **You read a whole map with its version.**
  `GET /api/concept-maps/<id>/resource` answers
  `{ "resource": …, "version": … }`: in `clone` mode the live edit's map when
  there is one, else the current build's map; in `worktree` mode the map's
  file. `resource` is `null` when there is no map. The `version` is opaque.
  When the map's file is not valid JSON or not shaped as a ConceptMap and no
  live edit covers it, the answer is `422`.
- **`PUT /api/concept-maps/<id>`** takes `{ "resource": …, "version": … }`
  and replaces the whole map. Creating a map is a `PUT` naming the version a
  read gave for a map that does not exist. It answers:
  - `400` unless `resourceType` is `ConceptMap` and `id` is the map's id;
  - `409` when the map changed since the read or, in `clone` mode, the
    current build is of a previewed branch;
  - `422` with the loader's reason when the map would not load with the
    build's maps and the live edits that act, a map whose `group`, `element`
    or `target` is not a list of objects included.

  With any of these answers the workspace service stores nothing. When it
  stores the map, it removes
  the map's suggested edits for the codes the new map holds and writes an
  audit line, `concept-map-saved`, with the map as `conceptMap` and the
  signed-in user's name as `by`.
- **`DELETE /api/concept-maps/<id>`** takes `{ "version": … }` and deletes the
  map, with the same `409`, and `404` when there is no map. In `clone` mode,
  deleting a map the current build has stores a live edit with no map, which
  acts as the file's removal, and the workspace service pushes it to git as
  one. Deleting a map only
  a live edit made removes that live edit, unless a push already wrote the map
  to git. Then the live edit stays, with no map, and the next push removes the
  file. Approve and entry writes on a map a live edit deletes answer `409`,
  and a `PUT` creates it again. The delete removes the map's suggested edits
  and writes an audit line, `concept-map-deleted`, with the map as
  `conceptMap` and the signed-in user's name as `by`.
- **The answers.** In `clone` mode a `PUT` or `DELETE` answers
  `{ "ok": true, "revision": …, "version": … }` with the map's new version,
  and an entry delete `{ "ok": true, "revision": … }`. In `worktree` mode a
  `PUT` writes the map's file in the canonical form Approve writes, a `DELETE`
  removes the file, and both publish the workspace and answer
  `{ "ok": true, "file": …, "build": … }`. An entry delete answers
  `{ "ok": true, "file": … }`. When the workspace does not publish, the answer
  is `409` and the file stays as written.

### Pushing live edits to git

Git stays where maps travel between environments, so a live edit reaches
another one through a push to git.

- **Push to git writes the live edits to the workspace repository.** The Code
  mappings page shows **Push to git** in `clone` mode while edits are on. It
  sends `POST /api/concept-maps/push` with `{}`, which goes to the workspace
  service. The workspace service builds one commit in a scratch git worktree
  of its clone and pushes it with the workspace's own remote and credential
  (`INTERBOX_WORKSPACE_GIT_URL`, `INTERBOX_WORKSPACE_GIT_KEY`). Its checkout
  does not move, it publishes no build, and it does not consult
  `INTERBOX_WORKSPACE_ACCESS`. The key needs write access (see
  [When the key needs write access](../deploy/workspace.md#when-the-key-needs-write-access)).
- **One push runs at a time**, also across workspace services: a push holds a
  lease in PostgreSQL for up to 15 minutes and checks it is still its own
  before it records its links, before each write to the remote, and before it
  takes links back.
- **A push carries every live edit that acts**, active or diverged. The push
  leaves a suspended edit out and names it. A landed edit that waits for the
  replicas adds nothing, and the push never carries a suggested edit.
- **The push merges each map three ways.** It merges the base, the live edit
  and the map at the tip of the base branch, entry by entry and top-level
  field by field. A clean merge goes into the commit, in the file format
  Approve writes, and the push removes a map the live edit deleted. So a push never
  undoes what the base branch gained since the deployed build, and a map
  whose merge equals the base branch's map adds nothing.
- **The push writes each map into the file that holds it** on the base
  branch, in a subfolder of `src/terminology/concept-maps/` too. A map the
  base branch lacks goes into `src/terminology/concept-maps/<id>.json`.
- **The push leaves out a map that conflicts.** When the base branch changed
  an entry or a field the live edit also changed, to another value, the push
  leaves the map out and names it in the answer, and its live edit carries
  `pushConflict` with the entries and fields in conflict. The push leaves out
  a clean merge that would not load with the base branch's other maps the
  same way, its mark carrying the loader's reason. A push marks again only the
  maps it carries, so a map that merges cleanly loses its mark, and a
  suspended map keeps its mark until a push merges it. Once you deploy a build
  with the base branch's change, the map is *diverged*: Keep makes the next
  push carry the live edit's value, and Take git drops the live edit.
- **A push remembers each map it sent.** It records on each live edit it
  carried, or found the base branch already holding, one link per push: the
  base it merged against and the live edit's map it sent. A push whose map
  equals that base adds none. The push records the links before the commit
  leaves, and when a live edit changed while it built the commit, it builds
  the commit again. Once git holds a push, the next push merges with that
  push's map in place of the base and forgets the links after it, and a build
  of `INTERBOX_WORKSPACE_GIT_REF` that holds it makes it the edit's base. So
  an entry you revert or remove after a push, before the deploy that carries
  the push, keeps acting and goes out with the next push, and a deploy that
  holds only the first of two pushes does not bring back what the second
  removed.
- **In `pr` mode, the default,** the push rebuilds the branch
  `terminology/<ref>`, where `<ref>` is `INTERBOX_WORKSPACE_GIT_REF`, as the
  base branch's tip plus one commit, and pushes it with `--force-with-lease`
  against the tip `git ls-remote` reported. Open a pull request from it into
  the base branch. With nothing left to push, the push deletes the branch,
  under the same lease, which closes its pull request, so the pull request
  always shows everything not yet merged and nothing discarded. The branch
  belongs to Interbox: a commit you add to it by hand is gone at the next
  push, and a reviewer may see it replaced while reading. When the branch
  changed on the remote between the listing and the push, git refuses the
  push: push again.
- **In `direct` mode** the push lands one commit on the base branch's tip.
  When the base branch moves in between, it fetches the new tip, merges again
  and pushes again, three attempts in all. The Repository screen refuses to
  commit to the tracked branch or the default branch. This push does not,
  because a setting chose it.
- **The base branch** is `INTERBOX_CONCEPT_MAP_PUSH_BASE` when set, or else
  `INTERBOX_WORKSPACE_GIT_REF`, the branch the deployment tracks. A deployment
  that tracks a tag pushes onto the remote's default branch in `pr` mode, and
  in `direct` mode refuses the push until `INTERBOX_CONCEPT_MAP_PUSH_BASE`
  names a branch.
- **The answer** is `{ mode, base, branch, commit, compareUrl, pushed,
  leftOut, authors, branchDeleted }`. `commit` is `null` when there was
  nothing to push, and then the push writes no commit. `branchDeleted` is
  `true` when that push deleted the `pr` branch from the remote, and `false`
  otherwise. `compareUrl` links a GitHub remote's comparison of the branch
  with its base when a `pr` push wrote a commit, and is `null` otherwise.
  `pushed` names the maps in the commit, `leftOut` the maps left out, each
  with `reason` `push-conflict` or `suspended`, and `authors` the people whose
  live edits the commit carries. The push makes the commit under the identity the
  Repository screen commits under, and lists those people as `Edited-by:`
  trailers, with the time of the push as `Pushed-at:`, so two pushes of the
  same maps write different commits.
- **A refused push answers `409`** with `error`:
  - when the remote refuses the push, with git's message, such as a hook's or
    the lease's;
  - when another push is running, or this one outlived its lease;
  - when the live edits kept changing while the workspace service built the
    commit;
  - when edits are off;
  - in `worktree` mode, where there are no live edits and the developer
    commits;
  - in `direct` mode on a tag without a base branch;
  - in `pr` mode when `INTERBOX_CONCEPT_MAP_PUSH_BRANCH` names the base, the
    tracked ref or the remote's default branch.

  The dashboard assistant's credential gets `403`.
- **What a refused push keeps.** A push whose refs the remote rejects, as
  git's `! [rejected]` line reports, puts back the links it recorded, and then
  drops a deletion of a map git never had. The conflict marks stay. A push
  that lost its lease records no links and takes none back. Any other failed
  push keeps its links, a timeout or a key without write access included. A
  link whose map git does not hold keeps the live edit from landing until a
  later push forgets that link.
- **Each push that succeeds writes an audit line**, `live-edits-pushed`, with
  the signed-in user's name as `by`.
- **The live edits land after the merge.** Once you merge the pushed changes
  into the branch the deployment tracks and deploy a build with them, git
  holds each live edit's changes and the edit lands as
  [described above](#live-edits-and-new-builds), a map the push merged with the
  base branch's own changes included. A deployment that tracks a tag keeps its
  live edits until it runs a tag that contains them.

The variables that set the push's mode, base branch and branch are under
[Environment](operating.md#environment) in Operating pipelines.

### Turning edits off

`INTERBOX_CONCEPT_MAP_EDITS_ENABLED=false`, set on the workspace service,
refuses every approval, every suggestion, every
[entry delete, whole-map edit and map delete](#editing-a-map), Keep, Take git
and Discard, and Push to git with `409`, in either mode. The live edits stored
before keep acting, and each new build still judges them as it does with edits
on.
