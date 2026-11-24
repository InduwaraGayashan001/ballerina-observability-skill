# brokered_queue: brokered messaging clients

RabbitMQ, Azure Service Bus, AWS SQS, Google Pub/Sub, IBM MQ, JMS, ActiveMQ, Solace, MQTT QoS ≥ 1.

The broker owns delivery state. Every message is settled explicitly, and the outcome of that settlement is what this category adds over the others. There is no offset, so there is no lag; queue depth needs a management API.

## Reference

**Status: pending.** See `registry.yaml`. Until a module is merged, this file describes the agreed shape; the code pointers below are to open work and are not yet references.

- Tracing: RabbitMQ, PR ballerina-platform/module-ballerinax-rabbitmq#1189 (open).
- Metrics: Azure Service Bus, branch `observability` (planned), following core/metrics.md.

When the first module merges, the update pipeline replaces this section with commit-pinned links.

## Distribution

Needs span links (client pull receive, settlement linked to messages, transactions) → 2201.14.2.

## Hook points

| Where in the connector | Tracing | Metrics |
|---|---|---|
| Client init / listener init | — | attach the observer; `event_links_active` registered at 0 |
| Every send path (send, batch, scheduled, reply) | inject context into the message headers; publish tags on the runtime span | `published` per message, `success` / `failure`; outbound bytes; link state from the result |
| Listener dispatch, one message per handler call | per-delivery observer context in the strand properties; handler span is the publisher's **child** | `received` per message; inbound bytes; `inflight` +1 until settled |
| Client pull (`receive`, `consume`, `receiveBatch`) | links from the receive span to each message's publish context; delivery tags when it is a single message | `received` per message; inbound bytes; `inflight` tracked until settled or its lock expires |
| Settlement by the application (client or Caller) | `event.stage=settled`, `event.outcome` on the runtime span; links to the message's handler or receive span | `settled` per message with the outcome; `inflight` −1 |
| Settlement by the connector itself (auto-ack, auto-complete) | connector span `<org>/<module>/Listener:<action>`, child of the handler span | `settled`; `event_internal_operation_duration_seconds{operation.type=settle}` |
| Transactions | connector span `<org>/<module>/Transaction:commit\|rollback` linking the operations inside; `event.outcome=committed\|rolled_back` | settlements inside count when the commit succeeds |
| Error callback / connection failure | — | link state DOWN when the error says the broker is unreachable |
| Close / stop | — | link CLOSED; in-flight messages counted `released` |

## Settlement outcome mapping

| Broker operation | `event.outcome` |
|---|---|
| RabbitMQ `basicAck` | `accepted` |
| RabbitMQ `basicNack` with requeue | `released` |
| RabbitMQ `basicNack` without requeue | `rejected` |
| ASB `complete` | `accepted` |
| ASB `abandon` | `released` |
| ASB `deadLetter` | `rejected` |
| ASB `defer` | `modified` |
| SQS `deleteMessage` | `accepted` |
| SQS `changeMessageVisibility(0)` | `released` |
| Settlement call failed | `released` with `ack_failed`, or `lock_lost` when the broker reports a lost lock |
| Message given up after max deliveries (broker dead-letters it) | `rejected` with `redelivery_exhausted` where the connector can see it |

## In-progress kinds

- `inflight`: given to the application, not settled. With manual settlement this is the main saturation signal; its limit is `maxConcurrency` or the prefetch count.
- `buffered`: only when the connector itself holds fetched messages before dispatch. When the client SDK buffers internally (ASB processor prefetch), it is not observable; don't emit it.
- Backlog (queue depth) needs the broker's management API and is out of scope until a module exposes it.

## Per-message span tags

`event.position` = delivery tag (RabbitMQ) / sequence number (ASB); `event.key` = routing key / partition or session key; `event.redelivery_count` from `x-delivery-count` (RabbitMQ) or `deliveryCount − 1` (ASB); `event.outcome_reason` from the dead-letter reason when reading a dead-letter queue.

## Pitfalls seen

- RabbitMQ: the user name was in the `url` and `channel` tags. Strip credentials from every tag.
- RabbitMQ: creating an `ObserverContext` with no span in the listener broke the next traced call.
- ASB: Ballerina code returns early for the default lock token before reaching Java, so a Java-only hook never sees that failure. Accept the gap or check in the `.bal` side.
- ASB: the listener semaphore limits handling to one message at a time, so `maxConcurrency` above 1 does not raise in-flight above 1.
