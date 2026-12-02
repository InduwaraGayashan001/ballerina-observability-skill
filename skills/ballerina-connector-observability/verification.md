# Verifying an implementation

Unit tests cover the logic. This checklist covers what only a running system shows: the trace shape and the metric series.

## What is needed

| Piece | Needed? | How |
|---|---|---|
| Prometheus server | **No.** | Ballerina's `ballerinax/prometheus` serves the metrics itself at `http://localhost:9797/metrics`; read that endpoint with `curl`. Start a Prometheus or Grafana container only if the user asks for one. |
| Jaeger | Yes | `jaegertracing/all-in-one` container: OTLP on 4317, UI on 16686. |
| Broker or service | Yes | Its container or emulator, or a real cloud instance the user provides. |

## Set up (ask first, then start)

1. **Check the engine:** `docker info`. If it fails (for example `//./pipe/docker_engine` not found), ask the user to start Rancher Desktop. Never start or install a container engine yourself, and never suggest Docker Desktop.
2. **Reuse what is running:** `docker ps` and the ports (4317, 16686, the broker's port). If the user already runs Jaeger or the broker, use it and leave it alone.
3. **Ask before starting anything:** list the containers you want to start (image with an exact tag, name, ports) and wait for the user's yes. If the broker is a cloud service (an Azure namespace, AWS), ask the user for the connection details; put them only in the test app's `Config.toml`, never in the repository.
4. **Start only what was approved, marked as yours:** every container with `--rm`, a name starting with `obs-verify-`, and `--label obs-verify=true`, for example
   `docker run -d --rm --name obs-verify-jaeger --label obs-verify=true -p 16686:16686 -p 4317:4317 jaegertracing/all-in-one:<tag>`.
   If you need a network, create it as `obs-verify-net` with the same label.
5. A small Ballerina test app that imports the locally built module: one client that sends, one listener, and one client that pulls and settles manually. Don't end `main()` with `runtime:sleep()`: listeners only start after `main()` returns.
3. `Config.toml` of the test app:

```toml
[ballerina.observe]
tracingEnabled = true
tracingProvider = "jaeger"
metricsEnabled = true
metricsReporter = "prometheus"

[ballerinax.jaeger]
agentHostname = "localhost"
agentPort = 4317
samplerType = "const"
samplerParam = 1.0
reporterFlushInterval = 2000
reporterBufferSize = 1000

[ballerinax.prometheus]
port = 9797
host = "0.0.0.0"
```

and `observabilityIncluded = true` under `[build-options]` in its `Ballerina.toml`, with `import ballerinax/jaeger as _;` and `import ballerinax/prometheus as _;`. Keep the test app outside the connector repository (a scratch folder), so it is never committed.

## Traces (Jaeger)

- [ ] A send followed by a listener delivery is **one trace**: the handler span is a child of the send span (one message per handler call), or the handler span carries links to each send (batch delivery).
- [ ] A client pull: the receive span is in the caller's trace and links to the send span of each message.
- [ ] Settlement spans carry `event.stage=settled` and the right `event.outcome`, and link to the handler or receive span of the message.
- [ ] Spans the connector starts itself (reply, auto-settle, transaction) have the `<org>/<module>/<Object>:<action>` name and the right parent.
- [ ] Per-message tags (`event.id`, `event.position`, `event.size`, `event.key`, `event.created`, `event.redelivery_count`) are on spans and **not** on any metric.
- [ ] No tag contains a user name, password, key or connection string.
- [ ] With tracing disabled, messaging still works and no span is produced.
- [ ] On a distribution without span links (if the module still supports one), everything except links still appears and nothing is logged about it.

## Metrics (Prometheus, `http://localhost:9797/metrics`)

Ballerina's reporter appends `_value` to every name (`event_total_value`) and exports durations as summaries with three time windows. Read through that.

- [ ] `event_total` has `received`, `published` and `settled` series with the expected outcomes, and counts **per message** (send 10, see 10).
- [ ] Every `event_total` series has the same tag keys; inapplicable ones read `none`.
- [ ] `event_bytes_transferred_total` inbound and outbound match the payload sizes sent.
- [ ] `event_inprogress{inprogress_kind="inflight"}` rises while a manual-settle handler holds messages and returns to 0 after settlement.
- [ ] `event_links_active` reads 1 while connected, 0 after stopping the broker (once an operation notices), 1 again after it comes back, and 0 after `close()`.
- [ ] `requests_total` and `response_time_seconds` for the connector's client calls carry `module`, `protocol`, `type`, `destination_template`.
- [ ] Gauges without statistics are one series each, not twelve.

## Tear down (always)

Do this when verification ends, **also when it failed or was stopped half way**, before reporting the result:

1. Stop the test app (`bal run` process) so ports 9797 and the broker connections are released.
2. Stop every container you started: `docker ps -q --filter label=obs-verify=true` → `docker stop <ids>` (`--rm` removes them). Remove `obs-verify-net` if you created it.
3. Check: `docker ps -a --filter label=obs-verify=true` is empty.
4. Leave alone: containers the user already had running, pulled images (they are reused next time; remove them only if the user asks), and the test app folder unless the user wants it deleted.
5. Tell the user what you stopped and that nothing of yours is left running.

## Dynatrace (optional)

- Spans arrive through OTLP. Filter with DQL, for example `fetch spans | filter \`event.outcome\` == "rejected"`.
- Classic Dynatrace only shows custom span attributes after they are allowed under Settings → Server-side service monitoring → Span attributes.
- The "Linked traces" tab only shows links across traces; links inside one trace are on the span itself.
