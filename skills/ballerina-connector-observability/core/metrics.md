# Metrics: the event_* vocabulary

Source of truth: the Kafka implementation, PR ballerina-platform/module-ballerinax-kafka#1297, merged at commit [`62e4591`](https://github.com/ballerina-platform/module-ballerinax-kafka/tree/62e45910cf8ae99aed722ae1d5ea2caa98a65e96) (`native/src/main/java/io/ballerina/stdlib/kafka/observability/`: `KafkaMetricsUtil`, `KafkaEventObserver`, `KafkaEventObserverContext`). Where the "Observability Standard for Event Integrations" document uses other names (`event_bytes_total`, `event_pending`, `event_operation_duration_seconds`, `transport`, `operation.name`, `pending.kind`), **use the names below**.

Metric names carry no module prefix. The module is a tag, so one query spans every connector.

## The metrics

| Metric | Kind | Unit | What one increment or sample means |
|---|---|---|---|
| `event_total` | counter | event | One event finishing one stage of its lifecycle (`event.stage`). Per event, never per call. |
| `event_bytes_transferred_total` | counter | bytes | Payload bytes moved, by `direction`. Only successful transfers. |
| `event_databinding_duration_seconds` | gauge with statistics | s | Binding received payloads to the handler's parameter type, once per dispatch per destination. Only where the connector binds a payload. |
| `event_internal_operation_duration_seconds` | gauge with statistics | s | A call the connector makes **on its own**: a listener's poll, an auto-commit, an auto-complete. Calls made by integration code are timed by the runtime instead. |
| `event_inprogress` | gauge | event | Events taken from the source and not finished, by `inprogress.kind`. |
| `event_links_active` | gauge | link | Links to the source that are up. `== 0` is the liveness check. |

What the connector does **not** time: handler runs and client calls made by Ballerina code (`send`, `poll`, `commit`, `ack` ...). The runtime already records those as `requests_total`, `response_time_seconds` and `response_time_nanoseconds_total`. The connector only **adds its identity tags** to the runtime's observer context (see "Tagging runtime calls" below), so those metrics can be filtered like the `event_*` ones.

## Tags

Dotted in code, underscored in Prometheus (`event.stage` becomes `event_stage`).

### Identity (every `event_*` metric)

| Tag | Value |
|---|---|
| `module` | The module name: `kafka`, `rabbitmq`, `asb`, ... |
| `protocol` | Wire protocol: `kafka`, `amqp`, `http`, ... |
| `type` | `client` or `listener` (decided from the Ballerina object type) |
| `server.address` | First configured broker or host, lower-cased, scheme stripped, IPv6 brackets removed. One broker is always one series. |
| `server.port` | Its port, or the protocol default when none is given |

`host` (the local hostname, from `InetAddress.getLocalHost().getHostName()`, resolved once) is added **only to the runtime observer contexts**, and omitted when it cannot be resolved.

### Destination

| Tag | Value |
|---|---|
| `destination.template` | Low-cardinality destination name: the topic or queue. Server-generated names are templated (RabbitMQ `amq.gen-*`). Comma-joined sorted list for an operation that spans several. `none` for links. |
| `destination.kind` | `topic`, `queue`, `exchange`, ... |
| `consumer.group` | Consumer group or subscription; `none` on publish and where it does not apply |
| `destination.partition` | Partition number where the set is bounded; `none` otherwise |

### Per metric

| Metric | Extra tags |
|---|---|
| `event_total` | `event.stage`, `event.outcome`, `event.outcome_reason`, `handler.name`, `event.type`, `event.backfill`, `consumer.group`, `destination.partition` |
| `event_bytes_transferred_total` | `direction` (`inbound`, `outbound`) |
| `event_databinding_duration_seconds` | `handler.name`, `error.type` |
| `event_internal_operation_duration_seconds` | `operation.type` (closed set per connector: `poll`, `commit`, `settle` ...), `error.type` |
| `event_inprogress` | `inprogress.kind`, `consumer.group`, `destination.partition` |
| `event_links_active` | `link.kind` (`connection`), `destination.template=none` |

### Values

| Tag | Values |
|---|---|
| `event.stage` | `received`, `published`, `settled` (and `confirmed` for sinks with delivery receipts) |
| `event.outcome` | received: `success`, `skipped`, `filtered`. published: `success`, `failure`. settled: `accepted`, `rejected`, `released`, `modified` (AMQP 1.0 terminal outcomes). |
| `event.outcome_reason` | `none`, `validation_failed`, `commit_failed`, `ack_failed`, `lock_lost`, `redelivery_exhausted`, `no_handler_matched`, `filtered` |
| `event.type` | `message` for brokers; `create`, `update`, `delete`, `read`, `truncate` ... for CDC |
| `event.backfill` | `none` where the source never backfills; `true` / `false` for CDC snapshot vs streaming |
| `handler.name` | The service method that got the event (`onConsumerRecord`, `onMessage` ...); `none` before a handler is chosen and for client receives |
| `inprogress.kind` | `buffered` (fetched, not yet given to a handler), `inflight` (given to the application, not settled) |
| `error.type` | `none` on success; the Ballerina error type name; the Java exception simple name; `_OTHER` when there is no name |

### The `none` rule

Every series of a metric must carry the same tag keys. When a tag does not apply at a stage, set it to `none` instead of leaving it out (for example `handler.name=none` and `event.outcome_reason=none` on a successful receive, `consumer.group=none` on publish).

Per-event values (message id, offset, sequence number, lock token, key, size) are **never** metric tags. They go on spans.

## Counting rules

- `received`: one increment per event when it arrives from the source. A poll or batch of N is N increments.
- An event the connector drops without giving it to the application is a **second** `received` increment with `outcome=skipped` or `filtered` and a reason. There is no separate discarded stage.
- `published`: one increment per event, `success` or `failure`. A failed batch send of 100 events is 100 `failure` increments (and one failed runtime call). Record `success` as the **last** statement of the send's `try`, after any tracing or transaction bookkeeping, or keep a `recorded` flag and record `failure` in the catch only when nothing was recorded yet. Otherwise an exception from the code after the send counts a message the broker took as both `success` and `failure` (RabbitMQ metrics PR).
- `settled`: one increment per event when its fate is decided, with the outcome. A failed settlement call leaves the event with the broker: count it as `released` with `commit_failed` / `ack_failed`, or `lock_lost` when the lock or partition was lost.
- **Exactly once per event.** Once an event's fate is counted, nothing counts it again. Typical double counts: `close()` / `stop()` counts the unsettled events `released`, then the application (a `Caller`, an in-flight handler after `immediateStop`) settles one of them; or a lock lapse is counted, then the late settlement fails. Remember what close or the lapse already counted (or check a `closed` flag) and skip it. Keep this separate from "not tracked because the tracking cap was reached", which must still count.
- **Connection loss settles nothing, but ends tracking.** When the connection or session that delivered unsettled events is lost, the broker will deliver them again. Count those events `released` (reason `none`) and remove them from `inflight` when the loss is reported (a disconnect callback, a shutdown listener), not only on `close()`; the redelivery is then a new `received`. Otherwise in-flight stays raised and the redelivered events are counted in flight twice (MQTT review).
- Bytes: count the serialized payload size, inbound on receive and outbound on a successful publish. Skip zero.
- `event_inprogress`: set the gauge to the current count for each (destination, partition, kind) series. When the series stops being meaningful (partition revoked, consumer closed), set it to 0 or unregister it.

## Gauges and statistics

- `event_inprogress` and `event_links_active` are created with an **empty** `StatisticConfig[]`. The default config emits twelve series per gauge.
- The two duration gauges use one shared config:

```java
private static final StatisticConfig DURATION_STATISTIC_CONFIG = StatisticConfig.builder()
        .percentiles(0.5, 0.75, 0.9, 0.95, 0.99)
        .expiry(Duration.ofMinutes(5))
        .buckets(10)
        .build();
private static final StatisticConfig[] NO_STATISTICS = new StatisticConfig[0];
```

Durations are in seconds (`(System.nanoTime() - startNanos) / 1_000_000_000.0`).

## Structure to copy

Three classes, named after the module:

1. **`<Module>EventObserverContext extends ObserverContext`**: constructors that add the identity tags, and a second constructor that also adds `destination.template` and `destination.kind`. It holds the tag-key constants.
2. **`<Module>MetricsUtil`**: static `report*` methods, one per metric: `reportEventStage`, `reportBytesTransferred`, `reportDatabindingDuration`, `reportInternalOperationDuration`, `reportLinksActive(delta)`, `reportInProgress`, `removeInProgress`. Each returns early when `!ObserveUtils.isMetricsEnabled()` and wraps the registry call in `try { ... } catch (Throwable t) { log.debug(...) }`. The registry is `DefaultMetricRegistry.getInstance()`.
3. **`<Module>EventObserver`**: one instance per client or listener object, stored as native data (`NATIVE_DATA_KEY`). It holds the parsed server, the consumer group, the link state and the unfinished events, and exposes entry points named after what happened (`polled`, `sendCompleted`, `committed`, `settled`, `closed` ...). `of(BObject)` returns a shared `DISABLED` instance when nothing is attached, so call sites never null-check.

### Link state

```
NEW --first success--> UP --failure says server unavailable--> DOWN --success--> UP
any --close()--> CLOSED (terminal)
```

- At attach time, register the series with value 0 (`reportLinksActive(ctx, 0)`), so liveness reads 0 instead of "no data".
- Increment on NEW/DOWN → UP, decrement on UP → DOWN and UP → CLOSED. A client still making its first connection has no link to lose.
- Judge the link only when an operation says something about it (a poll, a send result, an error callback). An idle client that has dropped idle connections is not down.
- **Every link registered is closed.** For each place that registers a link (the main connection, and any extra connection the connector opens by itself, such as a separate JMS connection for a topic send), name the path that closes it: `close`, `disconnect` and listener stop. IBM MQ registered a second link for a topic's send connection and never closed it, so `event_links_active` grew by one per topic. A listener stop that closes only the consumer and leaves the connection open (JMS) must still close the listener's link.
- **Close accounting runs even when the close throws.** Call `closed()` / `linkClosed()` and release the unsettled events in a `finally` (or in the catch as well), never only after a successful close. A close that throws has still given the resource up; leaving the link UP and the events in flight leaks both gauges for the life of the process (IBM MQ, JMS).

### Tagging runtime calls

```java
// In every native method behind a client remote function:
observer.tagRuntimeCall(env, destination);   // env = the call's Environment

// For a listener dispatch, on the context you put into the strand properties:
observer.tagRuntimeContext(observerContext, destination);
```

`tagRuntimeCall` fetches `ObserveUtils.getObserverContextOfCurrentFrame(env)` and, when it is not null, adds `module`, `protocol`, `type`, `destination.template` and `host`. It must not create a context when there is none.

Every native method behind a client remote function needs the call's `Environment` for this, including setup and teardown calls (IBM MQ `accessQueue`, `accessTopic`, `disconnect` were missed). Add the `Environment` parameter to the Java method; the `.bal` extern stays the same apart from the binding.

### Enabled and disabled observers

- An observer is **enabled when metrics or tracing is on**. Runtime tags are needed on spans even when metrics are off, so do not tie `enabled` to `isMetricsEnabled()` alone; gate each metric report on `isMetricsEnabled()` inside `MetricsUtil` instead.
- An observer shared with another object (a `Caller`, a message record) is attached **whether or not it is enabled**, so that object never falls back to the shared `DISABLED` instance with the wrong `type`.
- The shared `DISABLED` instance tags nothing: `tagRuntimeCall` and `tagRuntimeContext` return at once when the observer is disabled. In the RabbitMQ metrics PR, a disabled listener observer was not shared with the `Caller`, so with tracing on and metrics off the Caller's ack and nack spans got `type=client`, `destination.template=none` and `host` from the fallback, changing the existing tracing output.

## Wiring checklist

- [ ] Attach the observer in each client's and listener's init; call `closed()` / `linkClosed()` in close and stop, in a `finally` so a close that throws still runs it.
- [ ] For each link registered, the path that closes it (close, disconnect, listener stop), including links of connections the connector opens by itself.
- [ ] Connection or session loss releases that connection's unsettled events (see "Counting rules").
- [ ] Every client remote function, setup and teardown included: `tagRuntimeCall`, then the matching observer entry point with the result or error.
- [ ] `published` success recorded last in the send's `try`, so nothing after it can also count a failure.
- [ ] Listener: `received` per event, `bound` around data binding, `settled` from whatever settles (auto-ack, Caller methods), internal operations timed where the connector calls the broker by itself.
- [ ] `event_databinding_duration_seconds` wherever the connector binds a payload to a user type: the listener dispatch **and** a client receive that returns a typed payload. Both runs of the first Solace implementation forgot one of them.
- [ ] Error paths call the same entry point with the error, so `failure` and `error.type` are recorded.
- [ ] Every public observer entry point (`published`, `received`, `skipped`, `settled`, `bound`, `closed`, transaction helpers) catches `Throwable` **inside itself**. Wrapping only the `MetricsUtil` registry calls is not enough: the tag and context building around them can throw too, and an exception from an entry point called inside the connector's own `try` turns a successful broker call into an error returned to the user.
- [ ] Unit tests for server parsing, outcome mapping, the in-progress bookkeeping and a settlement after `close()`.
