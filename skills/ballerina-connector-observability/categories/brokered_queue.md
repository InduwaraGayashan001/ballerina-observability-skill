# brokered_queue: brokered messaging clients

RabbitMQ, Azure Service Bus, AWS SQS, Google Pub/Sub, IBM MQ, JMS, ActiveMQ, Solace, MQTT QoS ≥ 1.

The broker owns delivery state. Every message is settled explicitly, and the outcome of that settlement is what this category adds over the others. There is no offset, so there is no lag; queue depth needs a management API.

## Reference

**Status: complete.** Reference: Azure Service Bus (`ballerinax/asb`), PR ballerina-platform/module-ballerinax-asb#293, merged at commit [`b321f9f`](https://github.com/ballerina-platform/module-ballerinax-asb/tree/b321f9f9530b1cf85248323d213a457cde3d14ec), on 2201.14.2 / Java 25. It covers tracing and metrics, and has all four settlement outcomes, lock loss and a delivery count, which makes it the most complete broker to copy from.

Read these files at that commit (`native/src/main/java/io/ballerina/lib/asb/`):

| File | What to take from it |
|---|---|
| `observability/AsbMetricsUtil.java` | Metric names, tag sets, the `none` defaults, statistic configs |
| `observability/AsbEventObserver.java`, `AsbEventObserverContext.java` | Per-client observer: identity tags, `inflight` tracking, link state, lock-loss bookkeeping |
| `observability/AsbTracingUtil.java` | Header injection and extraction, settlement span tags and links, connector spans |
| `observability/AsbDeliveryObserverContext.java` | Per-delivery observer context, so the handler span is the publisher's child |
| `observability/AsbSpanLink.java` | Span links with the `NoSuchMethodError` fallback and the 128-link cap |
| `sender/MessageSender.java`, `receiver/MessageReceiver.java` | Where send, receive and settlement hooks go |
| `listener/MessageConsumer.java`, `NativeCaller.java`, `OnMessageAutoCompletableCallback.java` | Listener dispatch, `Caller` settlement, auto-complete connector spans |
| `native/src/test/.../observability/AsbObservabilityTest.java` | Unit tests to mirror (endpoint parsing, header handling, span identity, lock loss, disabled observer) |

### Second merged implementation: Solace

Solace (`ballerinax/solace`), PR ballerina-platform/module-ballerinax-solace#48, merged at commit [`87102cf`](https://github.com/ballerina-platform/module-ballerinax-solace/tree/87102cf4fcfd143da2033f1895f6a59d050c103f), on 2201.14.2 / Java 25. Follow ASB for the shape; read Solace for what ASB does not have. Where the two differ, ASB wins.

| File (`native/src/main/java/io/ballerina/lib/solace/`) | What to take from it |
|---|---|
| `observability/SolaceEventMetricsUtil.java`, `SolaceEventObserver.java` | Adding `event_*` **alongside** a module's existing metrics without touching them (the old `solace_*` classes are unchanged) |
| `observability/SolaceTransactionTrace.java`, `producer/ProducerActions.java` | Transactions ended by client remote functions (`commit` / `rollback` on producer, consumer and `Caller`): tags and links on the runtime's span, no connector span |
| `listener/SolaceMessageListener.java`, `AttachedService.java` | Listener dispatch on a new virtual thread (see Pitfalls); `AUTO_ACK` settlement as `Listener:ack` / `Listener:nack` connector spans |
| `observability/SolaceLinkEventHandler.java` | Link state from the SDK's session events (reconnecting, reconnected, down) |
| `native/src/test/.../observability/SolaceEventObserverTest.java`, `SolaceEventMetricsTest.java` | Unit tests to mirror |

### Also merged: RabbitMQ tracing

RabbitMQ (`ballerinax/rabbitmq`), PR ballerina-platform/module-ballerinax-rabbitmq#1189, merged at commit [`4b00a57`](https://github.com/ballerina-platform/module-ballerinax-rabbitmq/tree/4b00a570f8d9cc26e2596fa0b0c4d2f8422ee044), on 2201.14.2. Tracing only: it has no `event_*` metrics yet. `core/tracing.md` is written from this code (`native/src/main/java/io/ballerina/stdlib/rabbitmq/observability/`); read it for delivery tracking by delivery tag and multiple acknowledgement.

Also in progress (context only, not a reference):

- ActiveMQ Classic tracing and metrics, PR ballerina-platform/module-ballerinax-activemq.classic#14. It is merged into the `task/foundational-type-and-validation-changes` branch, not into `main`, so it can still change.
- RabbitMQ `event_*` metrics (ballerina-platform/module-ballerinax-rabbitmq#1191), IBM MQ (ballerina-platform/module-ballerinax-ibm.ibmmq#93), JMS (ballerina-platform/module-ballerinax-java.jms#162) and MQTT (ballerina-platform/module-ballerina-mqtt#307) tracing and metrics. Their review findings are in "Pitfalls seen".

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
| Transactions | When the application calls commit or rollback (a client remote function such as Solace `MessageProducer:commit`), tag the **runtime's** span: links to the operations inside, `event.stage=settled`, `event.outcome=committed\|rolled_back`, `event.batch_size`. Start a connector span `<org>/<module>/Transaction:commit\|rollback` only when the connector ends the transaction itself (no runtime span covers it) | settlements and publishes inside count when the commit succeeds; a rollback counts received messages `released` and publishes not at all |
| Error callback / connection failure | — | link state DOWN when the error says the broker is unreachable |
| Connection or session lost (disconnect callback, shutdown listener) | — | that connection's unsettled messages counted `released` and removed from `inflight`; the redelivery after reconnect is a new `received` |
| Close / stop | — | link CLOSED; in-flight messages counted `released`; both in a `finally`, so a close that throws still runs them |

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
| Solace `ack` | `accepted` |
| Solace `nack` with requeue | `released` |
| Solace `nack` without requeue | `rejected` |
| Commit of a transacted session | received messages `accepted`; a failed commit `released` with `commit_failed` |
| Rollback that makes the broker deliver the messages again (JMS session rollback) | received messages `released` |
| Rollback that only reverts acknowledgements (AMQP `txRollback`: the messages go back to unacknowledged on the same channel) | nothing settled; the messages stay `inflight` until acknowledged or the channel closes |
| Listener auto-ack where the connector settles by the handler's result: handler succeeded / returned an error or panicked | `accepted` / `released` |
| Listener auto-ack where the provider acknowledges when the handler returns, whatever it returned (JMS `AUTO_ACKNOWLEDGE` / `DUPS_OK_ACKNOWLEDGE`, IBM MQ) | `accepted`, also when the handler failed; say so in the changelog |
| Payload cannot be bound, and the connector rejects or dead-letters it itself | `rejected` with `validation_failed` |
| Payload cannot be bound, and the connector leaves it with the broker (no settlement call of its own) | received `skipped` with `validation_failed`; it stays `inflight` until it is settled or its connection closes (then `released`). Never add a nack or reject just to count it: that changes message handling |
| Settlement call failed | `released` with `ack_failed`, or `lock_lost` when the broker reports a lost lock (not counted twice if the lapse was already counted) |
| Lock lapses with no settlement (ASB) | `released` with `lock_lost` |
| Receive-and-delete mode (no settlement call exists) | `accepted` on delivery |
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
- ASB: take `server.address` and `server.port` only from the `Endpoint` part of the connection string, so the shared access key can never reach a tag. The port is 443 for AMQP over WebSockets, 5672 for the local emulator.
- ASB: settlement spans link to the send span and to the receive or handler span that handed out the message, **unless that span is already the parent** (a duplicate link adds nothing).
- ASB: `Caller` native methods needed the `Environment` to see the current span; the Ballerina API stayed the same.
- ASB: clients on the same queue or subscription share one `inflight` series; that is expected, not double counting.
- ASB: add the identity tags (`module`, `protocol`, `type`, `destination.template`, `host`) to the runtime's own client and handler metrics, so they filter like the `event_*` series.
- Solace: only the **first** message a listener delivered continued its publisher's trace. The runtime ignores the observer context in the strand properties when the service method is called again from the same native dispatch thread, so later handler spans started new traces without the connector's tags. Fix: call the service method from a new virtual thread and wait for it, which keeps the dispatch order. ActiveMQ Classic needed the same. Verification must check the second and later deliveries, not only the first.
- Solace: an `ack` or `nack` is only queued locally by the SDK, so its success does not prove the link is up; only operations that reach the broker (send, commit, a receive that returned a message, a delivery) mark it up.
- Solace: direct (non-persistent) messages and messages inside a transaction cannot be settled individually; count them `skipped` with `validation_failed` when the connector cannot hand them to the application, and never as settled.
- Solace: a pull consumer in the SDK's auto-acknowledge mode is acknowledged on delivery, so its messages are `accepted` when received.
- IBM MQ: a topic's `send` opened its own JMS connection and registered a second link that no close path removed, so `event_links_active` grew with every topic that sent. Close every link you register (core/metrics.md, "Link state").
- IBM MQ, JMS: `observer.closed()` ran only after `consumer.close()` / `session.close()` / `connection.close()` succeeded. Put it in a `finally`.
- JMS: the listener's `gracefulStop` and `immediateStop` closed only the consumer, so the listener link and its in-flight messages were never released. Stop must close the listener's link even when the connection object stays open.
- MQTT: unacknowledged QoS 1/2 messages stayed in flight after a disconnect, and were counted in flight again when the broker redelivered them. Release them on the disconnect callback.
- MQTT: `Caller->complete()` was made synchronous to tag its span with the outcome. Keep the settlement as asynchronous as it was (core/tracing.md).
- RabbitMQ metrics: a publish was counted `success` and then `failure` when code after the send threw; a disabled observer was not shared with the `Caller`, so its spans got the fallback's tags. See core/metrics.md.
- Moving to 2201.14.2 brought new Trivy findings on bundled jars (Jackson, proton-j). Run the repo's Trivy scan before opening the PR.
