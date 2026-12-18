# log_stream: streaming log consumers

Kafka, Azure Event Hubs, Redis Streams, NATS JetStream, Salesforce Pub/Sub events.

The client owns a cursor (offset, replay id). Progress is a number, so lag can be computed. "Settlement" is a commit of an offset, which settles every record below it in that partition at once. There is no queue, so queue depth is meaningless.

## Reference

**Status: complete.** Reference: Kafka (`ballerinax/kafka`), PR ballerina-platform/module-ballerinax-kafka#1297, merged at commit [`62e4591`](https://github.com/ballerina-platform/module-ballerinax-kafka/tree/62e45910cf8ae99aed722ae1d5ea2caa98a65e96), on 2201.14.2 / Java 25. It covers tracing and metrics, and its metric vocabulary is the agreed one for every category.

Read these files at that commit (`native/src/main/java/io/ballerina/stdlib/kafka/observability/`):

| File | What to take from it |
|---|---|
| `KafkaMetricsUtil.java`, `KafkaObservabilityConstants.java` | Metric names, tag sets, the `none` defaults, statistic configs |
| `KafkaEventObserver.java`, `KafkaEventObserverContext.java` | Per-client observer: identity tags, link state, per-partition `buffered` and `inflight` |
| `KafkaInflightRecords.java` | Tracking records until their offset is committed; release on rebalance and close |
| `KafkaTracingUtil.java`, `KafkaSpanLink.java` | Header injection and extraction; one link per record for batch delivery and poll |
| `KafkaRecordsObserverContext.java`, `KafkaObserverContext.java` | The handler's observer context for a batch (links, not a parent) |
| `KafkaTransactionTrace.java` | Producer transactions: commit and abort linked to the sends inside |

## Distribution

Needs span links (batch delivery to the listener, client poll, commit linked to records) → 2201.14.2.

## Hook points (as in the Kafka reference)

| Where | Tracing | Metrics |
|---|---|---|
| Producer / consumer / listener init | — | attach observer (`attachToProducer`, `attachToConsumer`); links registered at 0 |
| `send` | inject context into record headers; send span tags (`destination.partition`, `event.position` from the metadata) | `published` per record; outbound bytes; link state |
| Listener poll (connector-initiated) | strand properties for the handler call; handler span **links to every record** in the batch | `received` per record; inbound bytes; `buffered` per partition; `event_internal_operation_duration_seconds{operation.type=poll}` |
| Data binding before the handler | — | `event_databinding_duration_seconds` per topic; `buffered` → 0 |
| Client `poll` (application-initiated) | links from the poll span to each record; `event.batch_size` | `received` per record; records tracked `inflight` until committed |
| Auto-commit after handing records over | — | `settled accepted` (or `released commit_failed`); internal op `commit` |
| `commit` / `commitOffset` | `event.stage=settled`, `event.outcome=accepted`, links to the committed records | `settled` for every tracked record below the committed offset |
| Seek back after a payload error | — | the failed record and everything after it in the partition: `released validation_failed` |
| Rebalance (partitions revoked) | release tracked records | `released lock_lost`; unregister the partition's in-progress series |
| Transactions (producer) | `Transaction:commit\|rollback` spans linking the sends | — |
| Close | — | uncommitted records `released`; link CLOSED |

## Outcomes and kinds

- `settled`: `accepted` on a successful commit; `released` with `commit_failed` when the commit fails (offsets stay, records come again), `lock_lost` on rebalance, `validation_failed` on seek-back.
- `inflight`: records handed to the application and not yet committed, per partition.
- `buffered`: records a listener poll returned that binding has not yet handed over.
- `destination.partition` is a metric tag here (partitions are a bounded set).
- `event.position` = offset; `event.key` = record key (as a string where it decodes); `event.created` = record timestamp.

## Pitfalls seen

- The listener hands a whole poll to one handler call: there is no single parent, so use links, not `PROPERTY_TRACE_PROPERTIES`.
- Ballerina runs `main()` to completion before starting listeners: a `runtime:sleep()` at the end of `main()` in a test app stops the consumer from ever joining its group.
