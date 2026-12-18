# Tracing

Source of truth: the RabbitMQ implementation (`module-ballerinax-rabbitmq`, `native/.../rabbitmq/observability/`: `RabbitMQTracingUtil`, `RabbitMQSpanLink`, `RabbitMQDeliveryObserverContext`, `RabbitMQTransactionTrace`), with the Kafka implementation as the second example: PR ballerina-platform/module-ballerinax-kafka#1297, merged at commit [`62e4591`](https://github.com/ballerina-platform/module-ballerinax-kafka/tree/62e45910cf8ae99aed722ae1d5ea2caa98a65e96) (`KafkaTracingUtil`, `KafkaSpanLink`, `KafkaRecordsObserverContext`, `KafkaTransactionTrace`), which shows batch delivery with one link per record. Tag names follow core/metrics.md.

## Principle: enrich the runtime's spans, start very few of your own

The Ballerina runtime already starts a span for every client remote call (`send`, `consume`, `ack`, ...) and for every service method it dispatches to (`onMessage`, ...). The connector's job is to:

1. add tags to those spans,
2. tell the runtime which incoming trace context a handler span should continue,
3. propagate trace context into outgoing messages,
4. link spans to the messages they concern,
5. start its own span **only** for work no Ballerina call covers (a reply the listener sends, a commit or rollback, an auto-settlement the connector makes itself).

## Getting the current span

```java
private static ObserverContext observedContext(Environment environment) {
    return ObserveUtils.isTracingEnabled() ? ObserveUtils.getObserverContextOfCurrentFrame(environment) : null;
}
```

**Never create a new `ObserverContext` when this returns null.** A context without a span, left on the strand, broke the next observed call after a listener started with tracing enabled (fixed in RabbitMQ commit a186b79). If there is no context, there is nothing to tag.

Tags on the runtime's span:

- `observerContext.addTag(key, value)`: becomes a span tag **and** a tag on the runtime's metrics for this call. Use it only for low-cardinality values (identity and destination tags).
- `observerContext.getSpan().addTags(map)`: span only. Use it for per-message values.

## Propagation

### Inject on publish

```java
BSpan span = observerContext.getSpan();
span.extractContextAsHttpHeaders().forEach(headers::putIfAbsent);
```

- Gives `traceparent`, `tracestate` and `baggage` (W3C).
- `putIfAbsent`: a header the user set explicitly wins.
- Create the headers map even when the user passed none, so every message carries context.
- Write into the transport's own application header map: AMQP headers (RabbitMQ), record headers (Kafka), application properties (Azure Service Bus), message attributes (SQS).
- Do one injection point that every send path goes through (send, batch send, scheduled send, reply).

### Extract on receive

```java
static Map<String, String> traceHeadersOf(Map<String, Object> headers) {
    Map<String, String> trace = new HashMap<>();
    if (headers == null || headers.get("traceparent") == null) {
        return trace;                    // no traceparent: no context at all
    }
    for (String key : List.of("traceparent", "tracestate", "baggage")) {
        Object value = headers.get(key);
        if (value != null) {
            trace.put(key, asUtf8String(value));   // byte[] and broker string types decoded as UTF-8
        }
    }
    return trace;
}
```

## Listener: the handler span

Build a per-delivery observer context and hand it to the runtime through the strand properties. The runtime then starts the handler span from it.

```java
public class <Module>DeliveryObserverContext extends ObserverContext {
    public <Module>DeliveryObserverContext(..., Map<String, String> incomingTrace, Map<String, String> spanTags) {
        // identity + destination tags (addTag), handler.name
        if (!incomingTrace.isEmpty()) {
            addProperty(ObservabilityConstants.PROPERTY_TRACE_PROPERTIES, incomingTrace);  // parent = the publisher
        }
        this.spanTags = spanTags;
    }

    @Override
    public void setSpan(BSpan span) {          // called by the runtime once the handler span exists
        super.setSpan(span);
        if (span != null) {
            try { span.addTags(spanTags); } catch (Throwable t) { log.debug(...); }
            // remember the handler span here if settlement spans must link to it later
        }
    }
}

// where the service method is invoked:
Map<String, Object> properties = getProperties(function);
if (ObserveUtils.isTracingEnabled()) {
    properties.put(ObservabilityConstants.KEY_OBSERVER_CONTEXT, deliveryObserverContext);
}
runtime.callMethod(service, function, new StrandMetadata(isConcurrentSafe, properties), args);
```

**Call the service method from a fresh strand context.** The runtime reads `KEY_OBSERVER_CONTEXT` from the strand properties only when the call does not already run inside an observed context on that thread. If the connector calls the service method again from the same native dispatch thread, only the first delivery is the publisher's child; later handler spans start new traces. Solace and ActiveMQ Classic both hit this. Dispatch each delivery from a new virtual thread (or a short-lived thread) and wait for it, so ordering and back-pressure stay the same.

- Do this **unconditionally**, not only when observability is on. Waiting on a new virtual thread keeps the order, the back-pressure and the result of the call, so it does not change message handling; CDC, Solace and ActiveMQ Classic dispatch this way. Reviewers should not flag the new thread itself.
- What does count as a behaviour change is anything around the call. The helper returns the method's result and **rethrows every throwable unchanged**, checked ones included, so the dispatcher's existing error handling sees exactly what it saw before. Do not turn a non-`BError` throwable into a `BError`, route it to `onError`, or catch what the old code let through; if the old path has a bug (IBM MQ's poll loop hung on a non-`BError`), fix it in a separate change. Do not pass an interrupt of the dispatch thread on to the virtual thread (see categories/cdc.md).

**Never change how a settlement runs to tag its span.** If the connector settled asynchronously (on an executor, a callback, the SDK's own thread), keep it asynchronous: record the outcome (`settled`, the span's `event.outcome`) from that task when it finishes, and leave the runtime's span with the tags known when the call returns. Making the settlement synchronous so the span can carry its outcome changes behaviour for every user, observability on or off: MQTT's `Caller->complete()` moved `messageArrivedComplete` from an executor into `env.yieldAndRun`, so the handler now waited on the acknowledgement.

**Parent or link?**

- **One message per handler call** (RabbitMQ `onMessage`, Azure Service Bus `onMessage`): the handler span is a **child** of the publish span, through `PROPERTY_TRACE_PROPERTIES`.
- **A batch per handler call** (Kafka `onConsumerRecord` with N records): there is no single parent. The handler span gets **one link per record** to that record's publish context, up to the link limit.

## Client receive: links

A pulled message arrives inside a `receive` / `poll` / `consume` call span that already has its own parent (the caller's code). So the receive span cannot be the publisher's child; add a **span link** per received message to its publish context.

## Span links and the version fallback

```java
public final class <Module>SpanLink {
    // Span links need Ballerina 2201.14.2 or later. On earlier runtimes they are skipped.
    private static final AtomicBoolean SUPPORTED = new AtomicBoolean(true);
    private final Map<String, String> traceContext;   // traceparent / tracestate of the linked message
    private final Map<String, String> attributes;     // destination.name, event.position, event.key ...

    void addTo(BSpan span) {
        if (!SUPPORTED.get()) {
            return;
        }
        try {
            span.addLink(traceContext, attributes);
        } catch (NoSuchMethodError e) {
            SUPPORTED.set(false);                      // silent: no version warning
        }
    }
}
```

- Cap links per span (`MAX_SPAN_LINKS = 128`).
- Don't link a span to its own parent (compare trace id and span id from the two `traceparent` values).

## Settlement spans

The runtime's span for `ack` / `nack` / `complete` / `commit` / Caller methods gets:

- `event.stage=settled`, `event.outcome` (`accepted`, `released`, `rejected`, `modified`; transactions use `committed` / `rolled_back`)
- `event.batch_size` when one call settles several messages and every one of them was still tracked
- links to the settled messages' handler or receive spans, so the settlement can be found from the message's trace

To link back you need the span of each delivered message. Keep it either:

- on an object the settlement call already receives (the Caller, or native data on the message record), which is the simplest, or
- in a bounded per-connection store keyed by delivery id (RabbitMQ: `WeakHashMap<Channel, ConcurrentSkipListMap<deliveryTag, link>>`, at most 10000 entries, oldest evicted, cleared on channel shutdown). Kafka keeps a store per consumer and releases it on rebalance.

If any delivery in a multiple-settlement range was evicted, do not set `event.batch_size`: the count would be wrong.

## Spans the connector starts itself

```java
BSpan span = BSpan.start(parentSpan, serviceName, operationName("Listener", "reply"), true);
try {
    // do the work, add tags
} finally {
    finishSpan(span, failed);
}

static void finishSpan(BSpan span, boolean failed) {
    if (span == null) return;
    try {
        if (failed) {
            span.addTag(ObservabilityConstants.TAG_KEY_ERROR, ObservabilityConstants.TAG_TRUE_VALUE);
            span.setStatus(StatusCode.ERROR);   // io.opentelemetry.api.trace.StatusCode
        }
        span.finishSpan();
    } catch (Throwable t) {
        log.debug("Failed to finish a span", t);
    }
}
```

- Name: `<org>/<module>/<Object>:<action>` (for example `ballerinax/rabbitmq/Transaction:commit`), built from `ModuleUtils.getModule()` so it matches the runtime's own names.
- `opentelemetry-api` goes into `native/build.gradle` as `compileOnly` (the runtime provides it).
- Only when tracing is enabled, and only for work that no runtime span covers.

## Per-message span tags

Set on handler, receive and publish spans (span only, never metric tags):

| Tag | Value |
|---|---|
| `destination.name` | Actual queue or topic |
| `event.type` | `message` |
| `event.id` | Message id |
| `event.correlation_id` | Correlation id |
| `event.size` | Payload bytes |
| `event.key` | Routing key, partition key or session id |
| `event.position` | Offset, delivery tag or sequence number |
| `event.created` | Enqueue or produce time, epoch milliseconds |
| `event.redelivery_count` | Redeliveries so far (Azure delivery count minus one; RabbitMQ `x-delivery-count`) |
| `event.outcome_reason` | Dead-letter reason when reading from a dead-letter queue |
| `event.batch_size` | Messages in a batch call or a multiple settlement |
| `handler.name` | Service method |

## Rules

- Gate every path on `ObserveUtils.isTracingEnabled()`. One deliberate exception, as in the ASB reference: when tracing is **off** and metrics are on, the handler's observer context may be a plain `new ObserverContext()` with the identity tags, so the runtime's own handler metrics carry them. That is safe because no tracing observer runs. A context without a span is a bug only while tracing is **on** (see "Getting the current span"); reviewers should not flag the metrics-only case.
- Wrap every observability call in `catch (Throwable t) { log.debug(...) }`.
- Inject the connector's native trace context (for example Solace's message tracing field) only when the user has not set `traceparent` themselves, so the property and the native field never name different spans.
- Never put credentials in tags: strip the user name from URLs and connection strings (RabbitMQ fixed `url` and `channel` tags that carried it).
- Don't change message behaviour for tracing, with one exception that is a fix: copying the request's correlation id onto a reply is correct (RabbitMQ did it in the same change).
