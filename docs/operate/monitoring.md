# Monitoring pipelines

The Interbox operations dashboard in Grafana shows which pipelines are falling behind,
how long their oldest items have waited and which replicas are reporting. Use the
[Interbox dashboard](dashboard.md) to inspect or retry a unit, or pause a pipeline.

## Connect the engine to your collector

Set `OTEL_EXPORTER_OTLP_ENDPOINT` on the engine to your OpenTelemetry Collector's base URL,
for example `https://collector.example.com:4318`. The engine sends OTLP/HTTP JSON to
`/v1/metrics` and `/v1/traces`. Use HTTPS outside the engine's trusted network.
Set `OTEL_EXPORTER_OTLP_METRICS_ENDPOINT` or `OTEL_EXPORTER_OTLP_TRACES_ENDPOINT`
to a full signal URL to override the base for that signal. With no base URL, only signals
with their own endpoints are exported. Interbox treats an empty endpoint as unset.

If the collector requires authentication, supply `OTEL_EXPORTER_OTLP_HEADERS` from a
deployment secret. For a bearer token, use `Authorization=Bearer%20<token>` and URL-encode
the token. Production engine logs go to standard output as JSON.

Give each installation a distinct `OTEL_SERVICE_NAME` and each replica a distinct
`INTERBOX_INSTANCE_ID` or hostname. Prometheus uses these as the `job` and `instance` labels.

To use Prometheus's [native OTLP receiver](https://prometheus.io/docs/guides/opentelemetry/),
start Prometheus with `--web.enable-otlp-receiver`. In the collector's metrics pipeline,
use an `otlphttp` exporter with `endpoint` set to your Prometheus URL plus
`/api/v1/otlp`. The exporter appends `/v1/metrics`. Route the traces pipeline to your
tracing backend. After the first metric export, query `interbox_engine_active` in
Prometheus and check that each replica appears under the expected job.

The engine exports metrics every minute by default. Set `OTEL_METRIC_EXPORT_INTERVAL`
in milliseconds (1 to 2,147,483,647) to change the interval. Each worker logs the first
export failure, recovery and any count of records the collector rejects. An invalid
export interval or sampling probability disables metrics and traces. Correct the
setting named in the log and restart the engine. Empty interval and sampling settings
use their defaults. To turn off OTLP export, unset all three endpoints.
`OTEL_SDK_DISABLED=true`, in any letter case, also disables workspace log events.
With only a traces endpoint, the engine records no operational metrics and takes no
queue snapshots.

## Read the Grafana dashboard

{% file src="../../assets/operations.json" %}
Interbox operations dashboard JSON
{% endfile %}

Import the JSON in Grafana, select your Prometheus data source and choose the
installation under **Service**. The dashboard expects
Prometheus's underscore metric names. Set **Rate window** to cover at least four
metric exports. The default five-minute window covers the default one-minute interval.
The replica and queue panels support export intervals up to 30 minutes.

The screenshots show the dashboard during a local benchmark run that delivers HL7v2
messages over MLLP to a test Aidbox.

{% carousel %}
![Overview row of the Interbox operations dashboard: ingest and sent rates, queue age, delivery p95 and unit errors, with pipeline flow, backlog age and delivery latency charts and the pipeline summary table](../../assets/operations-dashboard-overview.avif)
![Replica and queue health row showing one active replica and current queue data, above the processing and delivery queue depths and the sender decision charts](../../assets/operations-dashboard-queues.avif)
![Latency breakdown row: delivery p95 by pipeline, age at claim, engine operation duration and the sender time by phase chart with its deliver.http, deliver.sql and deliver.run shares](../../assets/operations-dashboard-latency.avif)
![Worker diagnostics and runtime resources rows: workers not running, worker restarts, engine CPU, resident memory and worker event loop delay](../../assets/operations-dashboard-runtime.avif)
{% endcarousel %}

- **Pipeline summary** shows rates, queue age, delivery p95 and queue state.
  **Paused** marks an operator pause and **Parked** marks a pipeline blocked by
  workspace validation. **Queue data current** means the active replica read the
  queue recently. For the pipeline's run status, check **Pipelines** in Interbox.
  Select a pipeline name to filter the dashboard or open its sender outcomes.
- **Sender decision volume** and **Sender retry and rejection share** show how
  often the sender retries or rejects an item relative to all its decisions.
  The same item can generate several decisions over time. A gap means there
  were no decisions or too few samples to measure the share.
- **Unit errors** estimates how many times units entered the error state in the selected
  time range. A dash means there is insufficient data to count errors. Use **Last error
  age** in **Pipeline summary** to find the affected pipeline.
- **Replica and queue health** explains missing queue values. **Processing replica**
  shows whether exactly one replica is active. **Queue data** shows whether that
  replica recently read queue depths and ages. Grafana hides shared queue values
  when multiple replicas report themselves active.
- **Latency** cards show **Above 7 days** when delivery p95 for at least one selected
  pipeline exceeds the histogram's range.
- **Sender time by phase** shows, per pipeline, the share of time the sender spent
  picking, loading, delivering and committing, and sleeping idle or in backoff. Delivery
  is split into `deliver.http`, the time with at least one HTTP request to the
  destination in flight, `deliver.sql`, the time in the delivery's own queue and state
  queries, and `deliver.run`, the rest of the sender function. When delivery
  is slow, the largest share names the phase to look at; a large sleep share means
  the sender was waiting, not slow.
- **Runtime resources** shows CPU cores and resident memory per engine replica.
  **Worker event loop delay** shows the largest scheduling delay by worker role
  during each export period. Use these panels when queue age rises or a replica
  restarts. Compare memory with container memory usage and its configured limit
  in your Kubernetes monitoring.

### Link to unit errors

For a dashboard scoped to one Interbox deployment, add a data link to the
**Pipeline name** field in **Pipeline summary**. Replace the example origin with
that deployment's dashboard URL. The link filters the Units view to errors
among units created in the selected Grafana time range.

```text
https://interbox.example.com/#/units?pipeline=${__data.fields["Pipeline"]:percentencode}&from=${__from:date:iso}&to=${__to:date:iso}&filters=%5B%7B%22field%22%3A%22status%22%2C%22value%22%3A%22error%22%7D%5D
```

If you use Tempo, search the same time range for the installation's service
name and the span attribute `interbox.pipeline` to find sampled operations.

## Alerting

These rules detect missing telemetry, zero or multiple active owners, stale queue
snapshots and a sustained backlog on an unpaused pipeline. Replace both occurrences
of `interbox-engine` with your installation's `job` label.

- The freshness cutoff allows two export intervals plus 15 seconds (135 seconds by
  default). If you change the interval, update both cutoffs and keep the Prometheus
  query lookback at least as long. Silence the missing-telemetry alert during planned shutdowns.
- The backlog alert fires when the oldest delivery item exceeds five minutes for ten
  consecutive minutes. Adjust `300` and `for: 10m` to your delivery objective and normal bursts.

```yaml
groups:
  - name: interbox
    rules:
      - record: interbox:replica_fresh
        expr: >-
          time() - interbox_engine_active_observed_at_seconds{job="interbox-engine"} <= 135
      - record: interbox:active_owner
        expr: >-
          (interbox_engine_active == 1)
          and on (job, instance) interbox:replica_fresh
      - record: interbox:sole_owner
        expr: >-
          interbox:active_owner
          and on (job) (count by (job) (interbox:active_owner) == 1)
      - record: interbox:queue_snapshot_fresh
        expr: >-
          interbox:sole_owner
          and on (job, instance) (interbox_pipeline_queue_snapshot_up == 1)
          and on (job, instance)
            (time() - interbox_pipeline_queue_snapshot_last_success_seconds <= 135)
      - alert: InterboxTelemetryMissing
        expr: absent(interbox:replica_fresh{job="interbox-engine"})
        for: 5m
        annotations:
          summary: Interbox replicas are no longer reporting fresh metrics
      - alert: InterboxActiveOwnerUnhealthy
        expr: max by (job) (interbox:replica_fresh) unless on (job) interbox:sole_owner
        for: 2m
        annotations:
          summary: Interbox reports zero or multiple active owners
      - alert: InterboxQueueSnapshotUnavailable
        expr: interbox:sole_owner unless on (job, instance) interbox:queue_snapshot_fresh
        for: 2m
        annotations:
          summary: The active Interbox replica has no fresh queue snapshot
      - alert: InterboxDeliveryBacklog
        expr: >-
          (interbox_pipeline_queue_oldest_age_seconds{interbox_queue="delivery",interbox_state="all"} > 300)
          and on (job, instance) interbox:queue_snapshot_fresh
          and on (job, instance, interbox_pipeline) (interbox_pipeline_paused == 0)
          and on (job, instance, interbox_pipeline)
            (interbox_pipeline_queue_pipeline_snapshot_at_seconds
              == on (job, instance) group_left interbox_pipeline_queue_snapshot_last_success_seconds)
        for: 10m
        annotations:
          summary: Interbox delivery backlog is older than five minutes
```

For Prometheus-managed alerts, save the YAML to a file listed in `rule_files`.
Reload Prometheus and check that the **Rules** page shows the `interbox` group
with healthy evaluations. Route notifications through Alertmanager.

For Grafana-managed alerts, load only the four recording rules in Prometheus.
Reload it and check the group on **Rules**. In Grafana, use each alert expression
and pending duration, set the no-data state to **Normal** (healthy expressions
return no series), and route notifications through a notification policy.

## Trace a delivery to Aidbox

Set `BOX_OBSERVABILITY_OTEL_TRACES_URL` on Aidbox to the collector's full HTTP trace
endpoint, such as `https://collector.example.com:4318/v1/traces`. The built-in
`aidbox()` sender forwards the active `sender.deliver` span's W3C `traceparent`
on FHIR requests. Open a sampled delivery trace to see the Interbox send, the FHIR
operation and the database spans Aidbox records. A custom sender can read the
outbound header from `ctx.traceparent`.

Interbox traces MLLP ingest, file-drop polls and reads, processing cycles and sender
cycles. Each worker cycle that takes work or fails starts its own trace. A cycle that
finds nothing to do exports no trace.

A sender cycle has a span for each phase: `sender.pick`, `sender.load`,
`sender.deliver` and `sender.commit`. Under `sender.deliver`, each query the delivery
runs against the queue or the sender's state is a `sender.deliver.sql` span, and each
`fetch` call the sender makes is a `sender.deliver.http` span that ends when the
response headers arrive. A custom sender gets the same spans. A request it makes
without `fetch` counts as sender code. A query span includes client and network
waits. Compare it with PostgreSQL execution time to investigate a slow phase.
Span attributes identify the operation and pipeline and exclude message bodies,
URLs, file names, error text and SQL parameters.

Each worker samples 5% of root operations by default. Set `OTEL_TRACES_SAMPLER_ARG`
to a probability from 0 to 1 to change that fraction. Child spans follow the root's
sampling decision. The operation-duration histogram includes every instrumented
operation, including those without a sampled trace.

## Workspace telemetry

A workspace can declare its own counters, histograms, spans and log events with
[`defineSignal`](../reference/step-context.md#custom-telemetry-definesignal-and-telemetryctx).
The engine exports them through the same endpoint, resource and sampling as its own telemetry:

- Metrics are named `interbox.workspace.<name>`, in the `interbox.workspace` scope, labelled
  `interbox.pipeline`, `interbox.worker` and `workspace.<key>` for each declared label.
  Histograms use the OpenTelemetry default buckets.
- A span is a child named `interbox.workspace.<name>` of the engine span that runs the step,
  such as `segment.process` or `mllp.ingest`, with the `interbox.pipeline` attribute. A
  failed body marks it as an error, without the error text. Without a sampled engine span the
  body runs with no child, and the engine starts no new trace for it.
- A log event is a JSON line on standard output at the declared level, with the message
  `workspace event`, the `event` name, `pipeline`, `stage` and `instance`, and the current
  `trace_id` and `span_id` when the step runs inside an engine span. The engine sends no logs
  over OTLP.

| engine state | metrics | spans | log events |
|---|---|---|---|
| `OTEL_SDK_DISABLED=true`, or no `TelemetryRegistry` | dropped | body runs, no span | dropped |
| no endpoint, or telemetry failed to start | dropped | body runs, no span | logged at `LOG_LEVEL` |
| exporting | recorded | child of a sampled engine span | logged, with trace ids inside an engine span |

Each worker writes at most 32 events and starts at most 128 spans a second, with at most 128
open at a time. Over these ceilings the engine drops the observation, still runs the span's
body, and logs one warning per kind for the life of the worker. Metrics aggregate in memory and
have no ceiling beyond the declared label lists.

Only the worker that runs the step records it, so series come per worker and replica, and a
worker restart resets its counters. Compute a rate per series before you add them up. A
signal's name, kind, unit, labels and meaning are a contract with your dashboards and alerts.
To change one incompatibly, declare a new name, such as `normalize_duration_v2`, and move
the queries. Adding a value to a label list is compatible within the limits.

## Metric reference

| OTLP metric | What it records |
|---|---|
| `interbox.engine.operation.duration` | Duration in seconds by pipeline, operation and success or failure. Service, instance, process and worker thread identify the source. For each delivery, `sender.deliver.http` and `sender.deliver.sql` record the time with at least one request or query in flight, and `sender.deliver.run` the rest. The three add up to `sender.deliver` while requests and queries run one after another, as in the built-in Aidbox sender. A sender that runs them at the same time counts the overlap in both parts, so the parts can exceed `sender.deliver`. |
| `interbox.pipeline.units` | Counter of committed unit transitions, labelled by pipeline and transition. `received` includes accepted inputs that were skipped during intake. `processed` includes units that skip processing output or move directly to `sent`. |
| `interbox.pipeline.items` | Counter of items queued by processing and items written by the sender, labelled by pipeline and transition. |
| `interbox.pipeline.sender.outcomes` | Counter of committed sender decisions by pipeline and outcome (`sent`, `retry`, `wait`, `rejected` and `dropped`). An unchanged item counts as completed. A retry that exhausts its attempts counts as rejected. |
| `interbox.pipeline.source.refusals` | Input refusal counter by pipeline and reason. Refused inputs can fail before a unit exists. |
| `interbox.pipeline.source.last_refusal` | Unix time of the most recent refusal by pipeline and reason, including a refusal before the first counter export. |
| `interbox.pipeline.last_received` | Unix time of the most recent accepted input by pipeline. |
| `interbox.pipeline.last_error` | Unix time of the most recent transition to `error` by pipeline. |
| `interbox.pipeline.sender.last_outcome` | Unix time of the latest retry or rejection by pipeline and outcome. |
| `interbox.pipeline.source.listening` | Whether a replica reports a running MLLP or bound webhook listener, by pipeline and transport. |
| `interbox.pipeline.queue.depth` and `interbox.pipeline.queue.oldest_age` | Number of observed entries and age of the oldest in seconds, by pipeline, queue and state. Processing counts units. Delivery counts sender items. |
| `interbox.pipeline.queue.capped` | The snapshot reached the inspection limit for this pipeline and queue. At `1`, depth and age are lower bounds. |
| `interbox.pipeline.queue.snapshot_up` and `interbox.pipeline.queue.snapshot_last_success` | Whether the replica has a current snapshot of at least one pipeline and the Unix time of its last successful read. A pipeline whose read fails is missing from that export. Loss of the lease, or a failed read of every pipeline, removes the shared queue and pause points from subsequent exports. |
| `interbox.pipeline.queue.claim_age` | Histogram of entry age in seconds when the processing or sender worker loads a claimed batch. Retries contribute another observation. |
| `interbox.pipeline.loop.sleep` | Histogram of seconds the processing or sender worker slept between cycles, by pipeline, `interbox.worker.role` (`segment` or `sender`) and `interbox.reason`: `idle` after a cycle that found no work or while the pipeline is paused, `backoff` after a failed cycle. Compare its sum with the sums of the sender phases in `interbox.engine.operation.duration` to tell a waiting worker from a slow one; the **Sender time by phase** panel does this. |
| `interbox.pipeline.delivery.duration` | Histogram of seconds from unit creation to the write that marks it `sent`, including bridge and zero-item transitions. A retry keeps the unit's creation time, so a unit delivered after a retry counts all the time since it was created. The exporter records an observation after the transaction commits. |
| `interbox.engine.heartbeat.last_success` and `interbox.engine.active` | Unix time of the most recent successful heartbeat and whether this replica holds the active lease. |
| `interbox.engine.active_observed_at` and `interbox.pipeline.queue.pipeline_snapshot_at` | Grafana checks these timestamps to exclude stale owners and queue samples. |
| `interbox.engine.export_interval` | Configured time in seconds between metric exports. Use it to set freshness and rate windows. |
| `process.cpu.time` | Cumulative user and system CPU time in seconds, reported once per engine replica. One CPU second per second is one core. |
| `process.memory.usage` | Resident memory of the engine process in bytes, including its workers. |
| `interbox.engine.worker.event_loop_delay` | Maximum scheduling delay above the 100 ms polling interval in each export period, in seconds, by worker and role. |
| `interbox.engine.stage.running`, `interbox.engine.stage.restarts` and `interbox.engine.stage.last_restart` | Current running state, total respawns, and Unix time of the most recent respawn for each stage. |
| `interbox.engine.workspace.reload_failed` | Whether the replica reports a workspace reload failure. The previous workspace may still be running. |
| `interbox.pipeline.paused` and `interbox.pipeline.parked` | Operator pause state and whether workspace validation parked the pipeline on the reporting replica. |
| `interbox.pipeline.file_drop.last_success` | Unix time of the file-drop source's latest completed poll, including an empty listing. A worker reports zero while awaiting its first completed poll. |

The active replica reports shared queue and pause state. The processing queue separates
`due`, `backoff` and `copying`. Ordering can hold a due unit. Age starts when the unit enters
the queue, including an operator requeue. Older entries use unit creation time.
The delivery queue separates `untried`, `waiting` and `retrying`.

The active replica samples up to 10,000 entries per pipeline and queue at most once every
15 seconds. When a queue reaches this cap, depth and oldest age are lower bounds. A zero
for a state means the sample contained no entries in that state. Use queues from the fresh
active replica's latest successful snapshot.

The replica reads each pipeline separately and limits the time of each read and of the
whole snapshot. A pipeline whose read times out is missing from that snapshot. The engine logs a
warning that names it, and another line when its read succeeds again. Its
`pipeline_snapshot_at` stays behind `snapshot_last_success`, so the dashboard and the backlog
alert leave it out while the other pipelines stay current. A snapshot that runs out of
time logs a warning, and the next one starts with the pipelines it did not reach.

If a snapshot exceeds the limit of 249 distinct pipeline names per process, the engine
logs an error, reports `snapshot_up=0` and omits the shared queue and pause metrics.

Prometheus translates OTLP dots to underscores and adds type and unit suffixes, such as
`interbox_pipeline_delivery_duration_seconds_bucket`. Calculate rates for individual
series before adding them across workers and replicas. With one-minute exports, this
query gives sent units per second by installation and pipeline.

```promql
sum by (job, interbox_pipeline) (rate(interbox_pipeline_units_total{interbox_transition="sent"}[5m]))
```
