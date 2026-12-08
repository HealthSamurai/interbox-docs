<!-- Each `bun run release` adds its release on top and rewrites the month's summary, keeping its wording (scripts/release/release-notes.ts). Fix a section or the summary by hand in a PR. -->

# Release notes

Each release ships the engine image and the SDK under one version.
[Updating the engine](upgrade/updating.md) says how to move to a new one; do what a release's
**Upgrade notes** say before it runs.


## December 2026

**Features**

* **[Live edits of concept maps](operate/dashboard.md#approving-a-code)**: approving a code on the dashboard's Code mappings page puts the mapping to work on every replica at once, with no new build, and the page can push these edits to the workspace's git repository. (2.6.0)
* **[Reading and writing XML](reference/built-in-stages.md#xml-xmlreader-and-readxml)**: pipelines read C-CDA, CDA or any other XML with XPath 1.0 and build XML documents through a new XML module. (2.6.0)
* **[Monitoring pipelines](operate/monitoring.md)**: Interbox exports metrics and traces over OTLP/HTTP, and a new page covers metrics, traces and alerts and ships a Grafana operations dashboard and Prometheus alerting rules. (2.7.0)
* **[XML and C-CDA in the unit inspector](operate/dashboard.md)**: the dashboard shows a stored C-CDA document section by section and any other XML as a tree and raw view, and picking an element shows its XPath. (2.6.0)
* **[Pin a deployment to a commit](deploy/workspace.md#pointing-a-deployment-at-a-workspace)**: an operator can pin a deployment to one commit of the workspace's git repository, and the deployment keeps running that commit whatever is pushed to the repository until the operator changes the pin. (2.8.0)

**Improvements**

* Interbox sends queued versions of the same record back to back, where before it sent one per second, and keeps their order. (2.5.4)
* Interbox writes a stored message's search text once and no longer rewrites the search index on later status changes, which lowers the write cost of searchable pipelines and makes search, facets and queue reads faster ([System requirements](deploy/requirements.md)). (2.7.0)
* Interbox merges the free-text search index's pending entries in the background every second, so a write that a sending system waits on no longer pays for the merge ([System requirements](deploy/requirements.md)). (2.6.0)
* Each engine process publishes its live metrics over one PostgreSQL connection, so pipelines hold fewer idle connections ([System requirements](deploy/requirements.md#postgresql)). (2.5.4)

**Bug fixes**

* Fixed the step that skips unchanged resources dropping the final version of a resource that changes from A to B and back to A in one mapping batch, and the Aidbox sender taking extra cycles to clear queued copies of a delivered resource ([Steps, store and senders](concepts/stages.md)). (2.5.5)
* Fixed the Aidbox sender writing a resource before the resource it points to, such as a DocumentReference before the Binary that holds its attachment ([Aidbox](reference/built-in-stages.md#aidbox-fhiritems-skipunchanged-and-aidbox)). (2.6.0)
* Fixed Interbox refusing HL7v2 messages over MLLP that declare the Windows-1252 character set. (2.5.4)
* Fixed a workspace deployment that tracks a git tag failing on every refresh after the first clone ([The workspace service](deploy/deployment.md#the-workspace-service)). (2.5.4)
* Fixed guarded Aidbox writes not recreating a resource that had been deleted in Aidbox 2611 or later. (2.7.0)

### 2.8.0

_8 December 2026_

<details>
<summary>Features</summary>

**Features**

* **[Pin a deployment to a commit](deploy/workspace.md#pointing-a-deployment-at-a-workspace)**: `INTERBOX_WORKSPACE_GIT_REF` takes a full commit id. Nothing pushed to the remote moves a pinned deployment; a new commit runs only when the variable changes. The pin wins over a branch chosen in the dashboard, and the dashboard refuses to choose another one. Push to git on a pinned deployment needs `INTERBOX_CONCEPT_MAP_PUSH_BASE`.

</details>

### 2.7.0

_7 December 2026_

**Upgrade notes**

* Replace `bun run hl7v2:simulator` with `bun run traffic-generator` in the workspace, and find its README in `utils/traffic-generator/`. The traffic generator that sends synthetic HL7v2 to the MLLP port now ships with the workspace template under the new name. See [Quick start](get-started/quick-start.md).

<details>
<summary>Features, improvements and bug fixes</summary>

**Features**

* **[Webhooks behind an Aidbox App](guides/webhooks.md)**: `webhookSource({ aidboxApp: true })` accepts calls that Aidbox forwards as an App call after it checks the sending system's OAuth token and access policy. The source stores the call's `request.resource`. It answers `400` to a body that is not an App call and counts it as `undecodable`.
* **[Input errors](concepts/errors.md)**: a step before the store can throw `domainError("input", …)` for input that can never pass. A webhook source answers `422` with an `OperationOutcome`, MLLP answers `AE`, and the refusal is counted as `input_error`. Other throws still answer `500`, so existing webhook pipelines answer as before.
* **[Monitoring pipelines](operate/monitoring.md)**: a new page covers metrics, traces and alerts. Set `OTEL_EXPORTER_OTLP_ENDPOINT` and the engine exports metrics and traces over OTLP/HTTP. The page ships a Grafana operations dashboard as JSON and Prometheus alerting rules.
* **[Trace a delivery to Aidbox](operate/monitoring.md#trace-a-delivery-to-aidbox)**: the built-in `aidbox()` sender forwards the W3C `traceparent` on FHIR requests, so one trace shows the Interbox send and the Aidbox operation. A custom sender reads the header from `ctx.traceparent`.
* **[Workspace telemetry](operate/monitoring.md#workspace-telemetry)**: `defineSignal` declares a workspace's own counters, histograms, spans and log events, and `telemetry(ctx)` records them through the engine's exporter.

**Improvements**

* Interbox writes a unit's search text once, when it stores the unit, and its later status changes no longer rewrite the trigram index. This lowers the write cost of pipelines that declare `search: "trgm"`. Unit search, facets and queue reads also run faster. See [System requirements](deploy/requirements.md).
* A webhook source logs each `500` with the kind of the outermost `domainError`. It logs at ERROR when the operator has to fix the fault, and at WARN for a `system` error. See [Errors](concepts/errors.md).
* The unit inspector shows a C-CDA document's narrative inside each section on **Sections**, next to its entries, and no longer has a separate **Document** tab. See [The dashboard](operate/dashboard.md).

**Bug fixes**

* Fixed `versionGuard` not recreating a resource that had been deleted in Aidbox 2611 or later.

</details>

### 2.6.0

_3 December 2026_

**Upgrade notes**

* Set `INTERBOX_CONCEPT_MAP_EDITS_ENABLED=false` on the workspace service before the new version runs if the Code mappings page should stay read-only. Edits are on by default, so every signed-in user can change concept maps and push them to git, at every `INTERBOX_WORKSPACE_ACCESS` level including `read` ([Upgrading from 2.5.5 or older](upgrade/updating.md#upgrading-from-255-or-older)).
* Check the workspace's concept maps before you upgrade. A concept-map file whose `group`, `element` or `target` is not a list of objects no longer loads.
* Push live edits to git before you roll the image back to 2.5.5 or older, and in `pr` mode merge the pull request too. An older image runs every live-edited map as git has it, and gives no warning ([Rolling back](upgrade/updating.md#rolling-back)).
* Retry by hand the units that were already at `error` on `code/unmapped_observation_code` before the upgrade. Interbox does not retry them when their code is approved. `interbox assistant errors triage` lists the ones whose code now resolves ([Retrying the waiting units](operate/dashboard.md#retrying-the-waiting-units)).

<details>
<summary>Features, improvements and bug fixes</summary>

**Features**

* **[Live edits of concept maps](operate/dashboard.md#approving-a-code)**: on a `clone` deployment, Approve on the Code mappings page stores the mapping as a live edit. The live edit acts on every replica at once, with no new build.
* **[Push to git](operate/dashboard.md#pushing-live-edits-to-git)**: the Code mappings page writes the live edits to the workspace repository. By default it rebuilds a `terminology/<ref>` branch for a pull request, and with `INTERBOX_CONCEPT_MAP_PUSH_MODE=direct` it pushes onto the base branch. `INTERBOX_CONCEPT_MAP_PUSH_BASE` and `INTERBOX_CONCEPT_MAP_PUSH_BRANCH` set the branches. The workspace key needs write access.
* **[Settling a live edit](operate/dashboard.md#settling-a-live-edit)**: when a new build changes a live-edited map, the page marks the map *diverged*. **Keep**, **Take git** and **Discard** decide which version acts.
* **[Editing a map](operate/dashboard.md#editing-a-map)**: the dashboard and API add, change and delete single entries, and replace, create or delete a whole concept map. An entry can record a code as `unmatched`.
* **[Retrying the waiting units](operate/dashboard.md#retrying-the-waiting-units)**: the active replica retries the units at `error` on an unmapped code once a new build or live edit maps that code.
* **[Assistant suggestions](operate/dashboard.md#approving-a-code)**: in `clone` mode, a code the dashboard assistant approves is stored as a suggested edit. The suggestion acts only after a person approves the code.
* **[Reading and writing XML](reference/built-in-stages.md#xml-xmlreader-and-readxml)**: the new `@health-samurai/interbox/xml` module adds the `xmlReader()` step and `readXml()`, which read C-CDA, CDA or any other XML with XPath 1.0. It also adds the `xmlWriter()` step and `writeXml()`, which build XML documents with `xmlElement()` ([Writing XML](reference/built-in-stages.md#writing-xml-xmlwriter-and-writexml)).
* **[XML and C-CDA in the unit inspector](operate/dashboard.md)**: a unit holding a C-CDA document gets **Sections**, **Document** and **XML** tabs, and other XML gets an **XML** tab with a tree and raw view. Picking an element shows its XPath.
* **[C-CDA reference](operate/dashboard.md)**: **Reference** has a C-CDA side next to HL7v2, with a switch in the page header. The dashboard assistant can look up C-CDA templates.

**Improvements**

* Interbox refuses to load a workspace that has two MLLP sources on the same `host` and `port`, and the error names both pipelines. Sources on port `0` still load together ([Built-in sources, steps and senders](reference/built-in-stages.md#sources-mllpsource-and-webhooksource)).
* Interbox merges the free-text search index's pending entries in the background every second, so a write that a sending system waits on no longer pays for the merge ([System requirements](deploy/requirements.md)).

**Bug fixes**

* Fixed the Aidbox sender writing a resource before the resource its relative `url` names, such as a DocumentReference before the `Binary` in its `Attachment.url`. Interbox now writes the named resource in an earlier request. If Aidbox does not store it, the resource that names it waits as `sender/reference_missing` ([Aidbox](reference/built-in-stages.md#aidbox-fhiritems-skipunchanged-and-aidbox)).

</details>

### 2.5.5

_2 December 2026_

<details>
<summary>Features and bug fixes</summary>

**Features**

* **[FHIRPath Patch](reference/built-in-stages.md)** support in `aidbox()` lets mappers use `withFhirPathPatch()` to update selected elements, such as one extension in an array.
* **[MLLP fallback character set](reference/built-in-stages.md)** support lets you set `fallbackCharset` on `mllpSource` to accept single-byte text from sending systems that leave `MSH-18` empty. Interbox uses the fallback when a frame is invalid UTF-8.
* **[Sender queue access](concepts/stages.md)** lets custom senders use `ctx.items.after(keys)` to handle later queued versions in the same cycle and return `"unchanged"` for items the destination already holds.

**Bug fixes**

* Fixed the Aidbox sender taking extra cycles to clear queued copies of a delivered resource and failing to count those copies as unchanged. This also fixes `skipUnchanged()` dropping the final version when a resource changes from A to B and back to A in one mapping batch. [Steps, store and senders](concepts/stages.md)
* Fixed Interbox missing reload requests made during startup before it began listening for them.

</details>

### 2.5.4

_1 December 2026_

<details>
<summary>Improvements and bug fixes</summary>

**Improvements**

* Interbox sends queued versions of one key back to back. Before, it sent them at one per second, even when the next version was ready. Per-key order is unchanged.
* Each engine process publishes its live metrics over one PostgreSQL connection. Before, every source, segment and sender thread held a connection of its own, so pipelines use fewer idle connections. See [System requirements](deploy/requirements.md#postgresql).

**Bug fixes**

* Fixed MLLP frames that declare Windows-1252 in `MSH-18` being refused.
* Fixed MLLP frames that could not be decoded being refused with `AE`. Interbox now answers `AA`, stores the frame decoded as windows-1252 and ends its unit at `engine/undecodable`, and a Retry runs the steps on that text. See [Errors](concepts/errors.md).
* Fixed a workspace deployment that tracks a tag failing on every refresh after the first clone. The workspace service now follows a tag that was moved, including one moved back to an older commit. See [The workspace service](deploy/deployment.md#the-workspace-service).
* Fixed a refresh discarding unpushed local commits on a workspace branch that has the same name as a tag.
* Fixed the engine not logging, at boot, the warning about rows left in 1.x tables that [Upgrading from 1.x](upgrade/from-1x.md) describes. The check gives up after 3 seconds when a table is locked, logs that it could not check, and the engine boots on.

</details>

## November 2026

**Features**

* **[Reading files from storage](guides/reading-files/README.md)**: Interbox reads the files that sending systems drop into SFTP, Amazon S3, Google Cloud Storage or Azure Blob Storage, one delivery at a time, and splits them into records such as CSV rows, NDJSON lines and HL7v2 messages. (2.2.0)
* **[Multiple replicas](deploy/deployment.md)**: several Interbox engine replicas share one database and use rolling updates. (2.4.0)
* **X12 support**: the Interbox SDK reads and writes any X12 transaction set it has an ASC X12 schema for and includes mappings for X12 278, and the dashboard shows X12 messages in a view with element names and code meanings. (2.2.1)
* **[Pause a pipeline](operate/operating.md#pausing-a-pipeline)**: the Pipelines page pauses and resumes a single pipeline, stopping its processing and delivery while its receiving sources keep accepting and storing data, and the pause holds across restarts and redeploys. (2.5.0)
* **[Parked pipelines](deploy/workspace.md#parked-pipelines)**: Interbox parks a pipeline whose own settings fail the load checks and keeps the other pipelines running, while the Pipelines page shows the error and Interbox tells sending systems to retry. (2.5.2)

**Improvements**

* Interbox commits large inputs and outputs in parts, each in a short transaction, instead of in one long transaction ([Operating pipelines](operate/operating.md)). (2.2.0)
* Interbox stores administrator sessions, trusted-device cookies and assistant transcripts in PostgreSQL, so they survive restarts and work across API replicas ([Securing dashboard access](secure/dashboard-access.md)). (2.4.0)
* Interbox retries a failed publish of [the workspace](deploy/workspace.md) after 30 seconds, doubling the wait up to 10 minutes, so a git or package registry outage clears without a new commit. (2.5.2)
* Interbox writes one JSON line per log record and logs each fault once with its recovery. (2.5.3)
* The SDK moves to fast-xml-parser 5, which clears 22 dependency security advisories. (2.4.0)

**Bug fixes**

* Fixed a failed database query writing its parameter values to the log; Interbox now logs only the number of parameters. (2.3.0)
* Fixed workspaces built on an incompatible SDK version crash-looping workers; Interbox now refuses a different major version at load and warns about a newer minor ([Keep the workspace SDK compatible](upgrade/updating.md#keep-the-workspace-sdk-compatible)). (2.4.0)
* Fixed [HL7v2](reference/hl7v2.md) fields with no component separator being read as empty, so a message could lose its message type or patient name. (2.4.0)
* Fixed MLLP acknowledgments missing the message ID when an HL7v2 message declared a field separator other than `|`, so sending systems could not match the acknowledgment to their message. (2.4.0)
* Fixed the Units field panel showing status and error counts that were too low on pipelines with many units; Interbox now counts these fields over all matching units ([Units and state](concepts/units-and-state.md)). (2.2.1)

### 2.5.3

_26 November 2026_

<details>
<summary>Features, improvements and bug fixes</summary>

**Features**

* **[PostgreSQL backups](deploy/postgres-backups.md)**: a new page covers what the Interbox database holds and what losing it costs. It also covers how to turn on point-in-time recovery on Cloud SQL, RDS and Azure, or with CloudNativePG and its Barman Cloud plugin on Kubernetes, and how to restore.

**Improvements**

* **[TLS to PostgreSQL](deploy/deployment.md#tls-to-postgresql)**: the docs recommend `sslmode=verify-full` in `DATABASE_URL`, with `sslrootcert` for a private CA. A future release of the database client will stop checking the certificate under `require`. Avoid `uselibpqcompat=true&sslmode=require`, which turns the check off.
* Interbox writes one JSON line per log record and logs each fault once with its recovery. The workspace service logs a failed publish once in full, stays quiet while the same error repeats, and logs one line when a publish succeeds again.
* A metrics publisher's failed connect, failed flush and client errors log at `warn` instead of `error`. The publisher re-sends every bucket on the next flush, so none of these failures loses data.
* Senders no longer rescan held units for each item they deliver.
* The image runs the engine's scripts from bundles. Call them without `.ts`: `bun scripts/migrate` and `bun scripts/import-1x`. See [Upgrading from 1.x](upgrade/from-1x.md#the-script).

**Bug fixes**

* Fixed migrations running together instead of each in its own transaction. Now a migration that cannot get a table lock during a rolling update gives way and retries. A failed migration leaves the ones before it applied, and the next start or build load continues from the failed one. See [Updating the engine](upgrade/updating.md).

</details>

### 2.5.2

_25 November 2026_

<details>
<summary>Features and improvements</summary>

**Features**

* **[Parked pipelines](deploy/workspace.md#parked-pipelines)**: a pipeline whose own source, store, sender or webhook settings fail the load checks is now parked instead of refusing the whole workspace. An example is an `env()` variable the engine's environment does not set. The workspace service publishes the build, the other pipelines keep running, and the Pipelines page shows the parked one as `Parked, not running` with its error. Requests to its webhook or pull sender path get `503` with `Retry-After: 60`, so senders retry rather than drop the input.

**Improvements**

* The workspace service retries a failed publish of the same revision after 30 seconds, doubling the wait up to 10 minutes, so a git or package registry outage clears without a new commit. See [The workspace](deploy/workspace.md). A new commit, a branch switch, **Sync now**, **Publish** and **Discard and update** still retry at once. A repeat of the same error is logged as one short warning.
* A replica that has no build loaded yet shows the failed revision and its error on the Instances page.

</details>

### 2.5.1

_25 November 2026_

<details>
<summary>Improvements</summary>

**Improvements**

* **[Dropping the 1.x tables](upgrade/from-1x.md#once-the-cutover-is-final)**: on its first start, Interbox drops the 1.x tables `hl7v2_in`, `ingestion_queue`, `resource_hash` and `source_state` if `hl7v2_in` and `resource_hash` are both empty, and skips any that are already gone. After that, rolling back to 1.x requires a restore.
* Workers load the storage SDKs and concept maps on first use instead of at start, so a worker that never uses them does not load them.

</details>

### 2.5.0

_24 November 2026_

**Upgrade notes**

* Move the image to 2.5.0 and the Helm chart to 0.4.0 together. Chart 0.4.0 adds the [workspace service](deploy/deployment.md#the-workspace-service), which builds the workspace and publishes it to PostgreSQL; every ready replica now ingests, and only the replica holding the active lease processes. A 2.5.0 engine under an older chart stays unready, and an older engine under chart 0.4.0 runs the workspace service's pod as one more engine; see [Upgrading from 2.4.x or older](upgrade/updating.md#upgrading-from-24x-or-older).
* Under Docker Compose, add a second service from the same image with the command `workspace`, the same environment and the same workspace mount as the main service. Set `INTERBOX_WORKSPACE_SERVICE_URL` on the main service to its port 3001. Without the workspace service no replica loads a build, and without the variable the Repository screen, workspace actions, concept maps and the assistant answer `404`; see [The workspace service](deploy/deployment.md#the-workspace-service).
* Set the readiness probe's path to `/api/ready` once you run 2.5.0. The chart's readiness probe defaults to `/api/health`, so without this change a new pod takes traffic before its listeners are up; see [Readiness](deploy/deployment.md#readiness).
* Plan the move as one-way: 2.5.0 drops the tables that 2.4.x replicas coordinate through, so a 2.4.x engine does not boot on the upgraded database. During the rolling update the 2.4.x pods stop their workers, MLLP listeners included, about 10 seconds after the first 2.5.0 pod migrates, and intake resumes once a 2.5.0 pod has loaded a published build; see [Upgrading from 2.4.x or older](upgrade/updating.md#upgrading-from-24x-or-older).
* Mount the data the workspace reads from outside its repository, and every folder a file-drop source reads, on every replica. Any replica can take the active lease, and each one runs the published build from its own cache; see [Replicas](deploy/deployment.md#replicas).
* Remove `ownership` from `defineSource` calls. The SDK no longer declares it, and every `defineSource` source runs on the active replica only; see [Pipelines](guides/own-source.md).
* Remove `INTERBOX_RUNTIME_ROLLBACK_INTENT`, `INTERBOX_RUNTIME_CONFIG_DIR` and `INTERBOX_WORKSPACE_INSTANCE` from your deployment. The engine no longer reads them.

<details>
<summary>Features</summary>

**Features**

* **[Pause a pipeline](operate/operating.md#pausing-a-pipeline)**: the **Pipelines** page has a **Pause** and a **Resume** button on each pipeline, and shows who paused it and when. While a pipeline is paused, Interbox stops its file and polled sources, its steps and its sender on every instance, and receiving sources keep accepting and storing what they receive. The pause holds across restarts and redeploys.

</details>

### 2.4.1

_23 November 2026_

<details>
<summary>Bug fixes</summary>

**Bug fixes**

* Fixed an engine that lost its coordination session leaving that session open after it reconnected. Interbox now ends its own dropped session when it reconnects.
* Fixed sources that are slow to start being treated as failed. Interbox now gives a source two minutes to start once its worker is ready.

</details>

### 2.4.0

_19 November 2026_

**Upgrade notes**

* Stop every engine and API process of the earlier release before you start this one: use `Recreate` or scale to zero, and confirm the old containers have terminated. A new engine stays `NotReady` while an older engine still reports, and nothing detects a legacy API process. Add replicas only after this first upgrade; see [Updating the engine](upgrade/updating.md).
* Replace `port` with a `path` on every `webhookSource`, point each sending system at its new URL, and set `INTERBOX_WEBHOOK_PORT` if your Service does not point at `3002`. The workspace fails to load if a source names a port, has no path, or shares a path with another source. All webhook sources now listen on that one port, told apart by path; see [webhookSource](reference/built-in-stages.md#webhooksource).
* Check that each MLLP feed's `MSH-18` names the character set it sends, and that feeds without `MSH-18` send valid UTF-8. Interbox now decodes each frame by `MSH-18` and answers `AE` to a frame it cannot decode, without storing it. Earlier releases stored such frames with non-ASCII characters replaced and answered `AA`. See [mllpSource](reference/built-in-stages.md#mllpsource).
* Rename any workspace state whose `defineState` name begins with `filedrop.` or `aidbox.`, and read the Aidbox sender's fingerprints through `fingerprints` from `@health-samurai/interbox/aidbox` instead. `defineState` now throws on these reserved prefixes, so such a workspace fails to load. Renaming leaves the old rows behind; see [Units and state](concepts/units-and-state.md).
* Fix any build errors in `server/actions.ts` and its imports before you update. A workspace whose actions fail to build is rejected: a reload keeps the previous workspace, and a first boot stays unready. See [Workspace actions](deploy/workspace.md).
* Set `INTERBOX_RUNTIME_ROLLBACK_INTENT` to a value not used before when you roll back to an earlier image or configuration. Without it, pods that start with a replaced image or configuration stay `NotReady`. See [Updating the engine](upgrade/updating.md).

<details>
<summary>Features, improvements and bug fixes</summary>

**Features**

* **[Pull sender](guides/pull-queue.md)**: `pullSender()` keeps the newest version of each record a pipeline produces. A system that cannot take inbound connections polls it through an Aidbox App with `receive`, `ack` and `search`. The page covers the queue API, the consumer contract and the Aidbox setup.
* **[Multiple replicas](deploy/deployment.md)**: several engine pods can now share one database and use rolling updates. Each pod needs its own cache and `INTERBOX_WORKSPACE_INSTANCE`, and readiness is checked on `/api/ready`. `GET /api/runtime` shows what blocks a cutover, and [confirm-termination](deploy/local-k3d.md) releases a pod that is gone.
* **[Source ownership](guides/own-source.md)**: `defineSource` takes `ownership: "singleton"`, the default, or `ownership: "replica"`. A singleton source runs on one replica under a lease, and another replica takes over when it stops. A replica listener binds on every pod and calls `ctx.ready()` once bound.
* **[Ordered store](concepts/stages.md#where-a-step-runs)**: `.store(postgresStore({ codec: "json" }), { ordered: true })` maps one unit at a time across replicas. Use it for mapping that reads state written by earlier units.
* **[Guarded Aidbox writes](reference/built-in-stages.md#guarded-aidbox-writes)**: `versionGuard: true` on `aidbox()` writes with `If-Match` and `If-None-Match: *`. A late or retried request can no longer overwrite a newer version. The sender's client then needs read permission as well.
* **[Destination scope](reference/built-in-stages.md#aidbox)**: `aidbox()` takes `destinationScope` to separate tenants served by one URL. Fingerprints are now keyed by destination URL and scope, so a resource with a fingerprint from an earlier release is delivered again.
* **[Webhook secret by Basic auth](reference/built-in-stages.md#webhooksource)**: a `webhookSource` accepts its `secret` as the password of `Authorization: Basic`, for sending systems that cannot add the `x-interbox-secret` header.

**Improvements**

* Administrator sessions, trusted-device cookies and assistant transcripts are stored in PostgreSQL, so they survive restarts and work across API replicas. Starting with a new `INTERBOX_AUTH_ADMIN_PASSWORD` revokes earlier administrator sessions; see [Securing dashboard access](secure/dashboard-access.md).
* Workspace action runs and their results are stored in PostgreSQL, so the run history survives restarts and is the same on every replica; see [Workspace actions](deploy/workspace.md#workspace-actions).
* The Repository tab's branch override now applies to every engine that shares the database and survives restarts; see [The workspace](deploy/workspace.md).
* The assistant's skills describe the 2.0 chain DSL and how to test a mapping. The `interbox assistant hl7v2-map` command is removed, since it failed on every 2.0 workspace.
* The SDK moves to fast-xml-parser 5, which clears 22 dependency security advisories.

**Bug fixes**

* Fixed workspaces built on an incompatible SDK version crash-looping workers with errors such as `ctx.x is not a function`. The engine now refuses a different major at load and warns about a newer minor; see [Keep the workspace SDK compatible](upgrade/updating.md#keep-the-workspace-sdk-compatible).
* Fixed MLLP ACKs having an empty `MSA-2` when a frame declared a field separator other than `|` or had a short `MSH-2`, so senders could not match the ACK to their message. The ACK now uses the sender's own delimiters.
* Fixed `getComponent(field, 1)` returning `undefined` for a field with no component separator, which made a bare `MSH-9` lose `message_type` and a bare `PID-5` lose `patient_name`; see [/hl7v2](reference/hl7v2.md).
* Fixed units that failed in a step after the store ending at `error` with empty attrs, so facets and filters on attrs such as `message_type` missed them; see [Steps](reference/steps.md).
* Fixed a step's real failure on a unit being replaced by `engine/write_failed` when its attrs could not be stored, for example a value too long for a declared index.
* Fixed approving a ConceptMap in the dashboard removing `sourceVersion`, `targetVersion`, `extension` and `id` from its groups.
* Fixed unmapped codes whose display contains `)` disappearing from the unmapped-codes queue.
* Fixed the workspace poll in `clone` mode watching the wrong branch when the remote also had a branch ending in the same name, such as `feature/main` next to a tracked `main`.
* Fixed edits under `server/` not reloading a `worktree` workspace, which left the API serving the old list of actions; see [The workspace](deploy/workspace.md).
* Fixed two engines on one host overwriting each other's workspace bundle, so one could load another checkout's workspace.
* Fixed a fractional `WEBHOOK_RETENTION_DAYS`, such as `0.4`, making every outbox sweep fail, so delivered webhook events were never removed.
* Fixed webhook egress checks letting through an IPv4 address written in IPv6 form, such as `[::ffff:169.254.169.254]`, which reached addresses they block in IPv4 form.
* Fixed a request path with malformed percent-encoding, such as `/%zz`, answering `500` instead of `404`.
* Fixed an unresolvable workspace URL, such as `file://./workspace`, emptying the dashboard's System health card. The Workspace row now reads misconfigured and gives the reason; see [Operating pipelines](operate/operating.md).
* Fixed the System health rows showing part of a password that contains `@`.
* Fixed the image's vulnerability attestation listing only fixable CRITICAL and HIGH findings, so an image with an unfixed CRITICAL looked clean. It now lists every finding Trivy reports; see [Supply chain security](secure/supply-chain.md).

</details>

### 2.3.0

_13 November 2026_

<details>
<summary>Features and bug fixes</summary>

**Features**

* **[Local and mounted folders](guides/reading-files/local-folder.md)**: `fileDropSource` reads a feed from a folder on the engine's own filesystem with `local({ dir })`, such as a network share mounted into the container or a host folder bound into Docker. Interbox reads a file once it stops changing between polls, and `minFileAge` sets how old a file must be before Interbox reads it.

**Bug fixes**

* Fixed `@health-samurai/interbox` failing to install from npm because the package did not include its X12 toolkit.
* Fixed a failed database query logging its parameter values. Interbox now logs only the number of parameters.

</details>

### 2.2.1

_13 November 2026_

<details>
<summary>Features, improvements and bug fixes</summary>

**Features**

* **X12 support in the SDK**: the `@health-samurai/interbox/x12` subpath reads and writes any X12 transaction set it has an ASC X12 XSD for. `x12Parser()` splits an interchange into one row per transaction set and fails non-conformant input with `parse/not_conformant`. The schemas are not bundled: point `INTERBOX_X12_SCHEMAS` at them. A workspace passes an `X12SetAsideRule` to set aside a sending system's deviations from the schema.
* **X12 278 mappings**: `x12/278` exports `x278RequestFromClaimBundle`, `x278ResponseFromRequest`, `x278DecisionToClaimResponse`, `x278NotificationToClaimBundle` and `x278ToExplanationOfBenefit`.
* **X12 in the dashboard**: a unit whose value starts with an ISA header opens on an X12 view. The view reads delimiters from the ISA and nests segments by HL level. It shows element names and code meanings, and puts the transaction, member and sender in the header. The Units list previews X12 one segment per line.
* **Outbound tab**: the Unit page lists the sender items that carry no FHIR resource, such as an X12 message posted to another system, and shows an X12 body in the X12 view. The body of a sent item is not kept, and the tab says so.

**Improvements**

* C-CDA conversion is no longer part of the Interbox package. `ccdaParser`, `@health-samurai/interbox/ccda`, the C-CDA reference and the C-CDA **Document** and **Raw XML** tabs on the [Unit page](operate/dashboard.md#the-dashboard) are gone.

**Bug fixes**

* Fixed the **Units** field panel counting `status`, `error_kind` and `error_step` over a sample, so pipelines with many units showed counts that were too low. Interbox now counts these fields over all matching units. For declared attrs, which are still sampled, the panel shows the sample size and the total. See [Units and state](concepts/units-and-state.md).

</details>

### 2.2.0

_6 November 2026_

**Upgrade notes**

* Set `retention` on every pipeline that relied on `INTERBOX_DONE_ITEMS_RETENTION_DAYS`, for example `pipeline("adt", { retention: "30d" })`, and deploy that workspace together with the engine. Interbox ignores the variable, and the first sweep after boot purges finished sender items older than 7 days. See [Updating the engine](upgrade/updating.md) and [Pipelines](concepts/pipelines.md#the-chain).
* Replace the `--certificate-identity` and `--certificate-oidc-issuer` options with `--key https://storage.googleapis.com/interbox-signing-keys/cosign.pub`, or a pinned `cosign.pub`, in your image checks and admission policies. Health Samurai's CI key now signs release images, `edge` and `main-<sha>` images, and the nightly scan attestations, so a check that accepts only the workflow identity fails on them. Keep the identity check as an alternative for earlier releases, as shown in [Supply chain security](secure/supply-chain.md#release-images).

<details>
<summary>Features, improvements and bug fixes</summary>

**Features**

* **[Reading files from storage](guides/reading-files/README.md)**: `fileDropSource` from `@health-samurai/interbox/files` reads files that sending systems drop into SFTP, Amazon S3, Google Cloud Storage or Azure Blob Storage, one delivery at a time. Steps such as `unpack()`, `ndjson()`, `csvRows()` and `hl7v2Messages()` split the files into records. The [`/files`](reference/files.md) reference lists every setting.
* **[Storage setup](guides/reading-files/sftp.md)**: the [SFTP](guides/reading-files/sftp.md), [Amazon S3](guides/reading-files/amazon-s3.md), [Google Cloud Storage](guides/reading-files/google-cloud-storage.md) and [Azure Blob Storage](guides/reading-files/azure-blob-storage.md) pages cover the access each storage needs and the fields of `sftp()`, `s3()`, `gcs()` and `azure()`.
* **[Sending files to Interbox](guides/reading-files/sending-files.md)**: a page for the sending system. It covers folder layout, the `_READY` marker file and its file list, and the naming and upload rules.
* **[Whole deliveries](reference/files.md#read-delivery)**: with `read: "delivery"`, Interbox stores all files of a delivery in Postgres as one unit. A step after the store reads them with `ctx.files.open(file)` or with `csvRows(file)`, `ndjson(file)`, `lines(file)`, `unpack(file)` and `hl7v2Messages(file)`.
* **[Config type of your own source](guides/own-source.md)**: `defineSource` takes its config type from the first parameter of `run` or `start`, and its row type from `SourceRunContext<Row>`, so no type arguments are needed.

**Improvements**

* Interbox commits an input or a unit's outputs of more than 1,000 rows or 4 MiB in parts, each in a short transaction, instead of in one long transaction. The units a copy makes are held until its last part lands. [Operating pipelines](operate/operating.md) and [Errors](concepts/errors.md) describe `copy_pending`, `source_error` and `engine/copy_incomplete`.
* Retry, Defer and deleting waiting items remove at most 10,000 items per request. Retry leaves a unit with items still waiting as `items_left`, and deleting all waiting items answers `more` while items remain ([Deleting waiting items](operate/operating.md#deleting-waiting-items)).
* [Reference lookups](reference/step-context.md#reference-lookups-definelookup-and-ctxlookup) in steps before the store run before the input's transaction opens, so a lookup no longer keeps that transaction open or the table locked.

**Bug fixes**

* Fixed 1.x `sftpSource` reading a missing `dir` as an empty directory. Each poll now fails with an error that names the directory. The source also reads a symlink that resolves to a file inside `dir` ([/builtins](reference/builtins.md)).
* Fixed a Postgres connection being left open when fetching a Databricks Lakebase credential failed.
* Fixed the Interbox image carrying Bun's OCI labels instead of its own.
* Fixed development logging losing a line logged as the process exited.

</details>

## October 2026

**Features**

* **[Chain pipelines](concepts/pipelines.md#the-chain)**: Interbox 2.0 declares a pipeline as a chain of a source, steps, a store, more steps and a sender, and the store keeps each input so that a retry runs the steps after it again. (2.0.0)
* **[Operating Pipelines](operate/dashboard.md#the-dashboard)**: the dashboard adds Pipelines, Instances, Units and Unit pages, and its home shows live per-pipeline rates of received, processed and sent units, the error rate, and the inputs refused before the store. (2.0.0)
* **[Upgrading from 1.x](upgrade/from-1x.md)**: Interbox moves the messages and delivered-resource fingerprints of a 1.x deployment into a 2.0 pipeline. (2.0.0)
* **[Custom senders](concepts/stages.md#definesender)**: a workspace defines its own sender to deliver items to any destination, and the sender answers for each item whether it is sent, retried, waiting or rejected. (2.0.0)
* **[Databricks Lakebase](deploy/lakebase.md)**: Interbox keeps its database on a Databricks Lakebase Autoscaling project and logs in as a service principal with OAuth, fetching and renewing its own database credentials. (2.1.0)

**Improvements**

* When Aidbox refuses a resource, the message lists every error that Aidbox or its validation reported, with the path and codes of each, and a wait names every missing reference ([Steps, store and senders](concepts/stages.md)). (2.0.2)
* The dashboard's counts and its status and error filters are faster on large pipelines, thanks to two indexes Interbox adds to every pipeline's units ([Units and state](concepts/units-and-state.md)). (2.0.1)
* Senders pick up items whose lease expired faster on a large delivery queue ([Updating the engine](upgrade/updating.md)). (2.0.1)
* The dashboard uses dompurify 3.4.17, which fixes two sanitizer bypass advisories. (2.0.0)

**Bug fixes**

* Fixed the 1.x import mapping and sending again every processed message, even one with no pending delivery, which could merge older content over newer in Aidbox ([Upgrading from 1.x](upgrade/from-1x.md)). (2.0.2)
* Fixed a retried unit keeping the skipped counts from its earlier run ([Errors](concepts/errors.md)). (2.0.2)

### 2.1.0

_29 October 2026_

<details>
<summary>Features</summary>

**Features**

* **[Databricks Lakebase](deploy/lakebase.md)**: Interbox keeps its database on a Databricks Lakebase Autoscaling project and logs in as a service principal with OAuth, fetching and renewing its own database credentials. Set `INTERBOX_DB_AUTH_METHOD` to `databricks-autoscale` along with the `INTERBOX_DB_DATABRICKS_*` variables; the page covers the settings and how to prepare the project.
* **[Connections from workspace code](deploy/lakebase.md#workspace-code)**: `postgresConfig()` from `@health-samurai/interbox/postgres` builds a `pg` config that logs in the same way the engine does, for workspace actions and admin scripts. `forgetRefusedCredential()` drops a token Postgres refused.
* **[Your own source](guides/own-source.md)**: a 2.0 workspace defines its own source with `defineSource` from `@health-samurai/interbox/chain`, as a push source with `run` or a pull source with `start` and `pollIntervalMs`. Pipelines that used a `defineSource` source no longer need to stay on a 1.x engine; the 2.0 version takes `receive` in place of `writeBatch`.

</details>

### 2.0.2

_28 October 2026_

**Upgrade notes**

* Check that Aidbox and its database can take more concurrent load, or set `INTERBOX_AIDBOX_CONCURRENCY=1` to keep the earlier behaviour. Each `aidbox()` sender now splits a send of about 100 resources or more into up to `INTERBOX_AIDBOX_CONCURRENCY` (4 by default) parallel requests, per sender and per worker. A slow answer that times out counts toward `maxRetries`. See [aidbox()](reference/built-in-stages.md#aidbox).

<details>
<summary>Features, improvements and bug fixes</summary>

**Features**

* **[Workspace action results](deploy/workspace.md#workspace-actions)**: an action's return value is now available as the `result` of its run, from `GET /api/workspace/actions/runs/<runId>`. `WORKSPACE_ACTION_RESULT_MAX_BYTES` sets the size cap.
* **[What a waiting unit waits for](reference/steps.md)**: a unit held by `notReady` or a thrown `NotReady` records the hold's reason and the attrs its steps set before it. The dashboard shows them.
* **[Rolling back a 1.x import without a restore](upgrade/from-1x.md#running-the-import-again-after-a-rollback)**: the upgrade guide adds a sturdier import Job for Git-only deployments. The Job keeps a copy of the 1.x tables in `interbox_pre2`, so you can roll back inside the database and run the import again. The guide also covers [cleaning up once the cutover is final](upgrade/from-1x.md#once-the-cutover-is-final).

**Improvements**

* The message of an Aidbox refusal lists every error Aidbox or `$validate` reported for the resource, with its path and codes, not only the first. A wait names every missing reference. A resource that has a missing reference and another error as well is rejected instead of waiting. See [Steps, store and senders](concepts/stages.md).

**Bug fixes**

* Fixed a retried unit keeping the `_skipped` counts from its earlier run. Retry, from the dashboard or with `retryUnits`, now clears them. See [Errors](concepts/errors.md).
* Fixed the 1.x import mapping and sending again every `processed` message, even one with no pending delivery. This could merge older content over newer in Aidbox. Such messages are now imported as `sent`, and the dry run counts them as `superseded`. See [Upgrading from 1.x](upgrade/from-1x.md).

</details>

### 2.0.1

_27 October 2026_

**Upgrade notes**

* Replace every script or integration that calls the 1.x messages, sources and stats routes, such as `GET /api/messages`, `POST /api/messages/retry` or `GET /api/stats/error-kinds`. Use the pipeline and unit routes instead: `GET /api/pipelines/:name/units`, `GET /api/units/:id`, and `POST /api/pipelines/:name/units/retry` or `/defer`. Interbox no longer serves the 1.x routes, so those calls fail. The remaining routes are listed in [Securing dashboard access](secure/dashboard-access.md).

<details>
<summary>Improvements</summary>

**Improvements**

* **[The dashboard](operate/dashboard.md#the-dashboard)** always opens on the 2.0 home, and the sidebar always lists **Pipelines** and **Instances**. The 1.x layout and message pages are gone, so the dashboard no longer falls back to the 1.x home when no pipeline has created its tables.
* The dashboard's counts and its `status` and `error_kind` filters are faster on large pipelines. Interbox adds two indexes of its own to every pipeline's units, as described in [Units and state](concepts/units-and-state.md). A pipeline that already holds units gets them in the background once its stages run. Until that build ends, its counts can be slow.
* Senders pick up items whose lease expired faster on a large delivery queue. The migration that builds the index makes the first boot after updating take longer, in proportion to the `sender_item` backlog. See [Updating the engine](upgrade/updating.md).

</details>

### 2.0.0

_27 October 2026_

**Upgrade notes**

* Rewrite every pipeline in the 2.0 chain DSL from `@health-samurai/interbox/chain`, and export `ChainRegistry` instead of `PipelineRegistry` and `MapperRegistry` from the workspace's `src/index.ts`. A 2.0 engine refuses to load a workspace that still registers a pipeline or a mapper through the root `pipeline()` or `defineMapper`, and names each one. The steps are in [Upgrading from 1.x](upgrade/from-1x.md).
* Replace the webhook events `parse_error`, `map_error`, `mapped`, `send_error` in each `.webhook({ on })` with the unit statuses (`received`, `processed`, `sent`, `skipped`, `error`, `deferred`) or `custom:<name>`, and update receivers for the new payload. Any other event name throws when the pipeline is declared. See [Status events](guides/webhooks.md#status-events).

<details>
<summary>Features and improvements</summary>

**Features**

* **[Chain pipelines](concepts/pipelines.md#the-chain)**: a pipeline is `source → steps → store → steps → sender`. You declare it with `.source()`, `.step()`, `.store(postgresStore({ codec }))` and `.sender()`, and write steps with `defineStep` over a `Batch`. The store keeps each input, and a Retry runs the steps after it again.
* **[Units and state](concepts/units-and-state.md)**: a new page on units, items, statuses and correlation across pipelines. It also covers pipeline state through `defineState` and `ctx.state`, and lookups of other units through `ctx.units`.
* **[Bridges](guides/bridges.md)**: one pipeline hands its items to another with `.sender(intoPipeline("b"))` and `.source(fromPipeline("a"))`. Each item becomes a unit of the second pipeline.
* **[Custom senders](concepts/stages.md#definesender)**: `defineSender` delivers items to any destination. Its `run` answers `"sent"`, `retry()`, `wait()` or `rejected()` for each item.
* **[Admin scripts](operate/admin-scripts.md)**: `@health-samurai/interbox/admin` lets a workspace script act on a pipeline without SQL against the engine's tables. It reads units and the delivery queue, and changes them with `retryUnits`, `deferUnits`, `deleteUnitItems`, `dropPending` and `forgetDelivered`.
* **[Operating Pipelines](operate/dashboard.md#the-dashboard)**: the dashboard adds Pipelines, Instances, Units and Unit pages. Its home shows live per-pipeline rates of received, processed and sent units, the error rate, and the inputs refused before the store.
* **[Finished sender items](concepts/units-and-state.md#items-fan-out-after-the-store)**: Interbox keeps a record of every item that leaves the sender queue, and the Unit page's FHIR resources tab lists these records. They are kept for `INTERBOX_DONE_ITEMS_RETENTION_DAYS` days, 7 by default.
* **[Upgrading from 1.x](upgrade/from-1x.md)**: Interbox moves the messages and delivered-resource fingerprints of a 1.x deployment into a 2.0 pipeline.

**Improvements**

* The dashboard shows when no workspace is linked.
* The dashboard uses dompurify 3.4.17, which fixes two sanitizer bypass advisories.

</details>
