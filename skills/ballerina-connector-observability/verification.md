# Verifying an implementation

The tests in [testing.md](testing.md) cover the logic and keep codecov's targets met. This checklist covers what only a running system shows: the trace shape in Jaeger and the metric series on the Prometheus endpoint.

## What is needed

| Piece | Needed? | How |
|---|---|---|
| Prometheus server | **No.** | Ballerina's `ballerinax/prometheus` serves the metrics itself at `http://localhost:9797/metrics`; read that endpoint with `curl`. Start a Prometheus or Grafana container only if the user asks for one. |
| Jaeger | Yes | A Jaeger all-in-one container (`jaegertracing/all-in-one` for Jaeger 1.x, `jaegertracing/jaeger` for 2.x): OTLP gRPC on 4317, UI and query API on 16686. Nothing else is needed. |
| Broker or service | Yes | Its container or emulator, or a real cloud instance the user provides. |

## Endpoint protection (applies to every step below)

Developer machines may run SentinelOne or similar behavioural protection. During verification:

- Run the test app only with `bal run` from the installed Ballerina distribution. Never run `java -jar` on its output and never use a JDK you downloaded. `bal build` on the test app is fine for checking compile errors, but never start the jar it leaves in `target/bin/`.
- Do not write helper scripts (PowerShell, Python, shell) anywhere and execute them. Query Jaeger and `/metrics` with direct `curl` commands and read the output (see "Reading the results").
- Do not download or unpack runtimes, JDKs, distributions or tools.
- Do not put the test app, its build output or anything you run in Temp, `%TEMP%`, `/tmp` or the Claude Code scratchpad.
- Do not enumerate or kill processes by name, command line or port (no `Get-CimInstance Win32_Process`, `Get-Process`, `tasklist`, `netstat -ano`, `Get-NetTCPConnection -OwningProcess`, `taskkill /IM`, `Stop-Process`, `pkill java`).
- Bind everything you start to `127.0.0.1`: container ports and the Prometheus endpoint.
- **No wait or poll loops.** Never write `for`/`while`/`until` loops, `seq`, `Start-Sleep`/`sleep` with a retry, or `curl` repeated on a timer, to wait for a broker, Jaeger, the app or a metric value. A process that calls a local endpoint every few seconds looks like malware checking in with its controller, and it is the step that was running when the first flagged session was killed. Run each check **once**. If the thing is not ready, tell the user what you are waiting for and wait for them to say "continue"; then run the same single check again.
- **No `sleep` at all** in a command, not even a single one before a check (`sleep 10; curl ...`). Waiting is the user's job.
- **Take the broker down only the graceful way, and only in the outage check.** To test failure handling, the only commands allowed are `docker stop -t 30 <your broker container>` and later `docker start <your broker container>`, each run once, as part of the outage check (see "Metrics"), on the broker container you started (name `obs-verify-...`, label `obs-verify=true`). Never use `docker pause`, `docker kill`, `docker restart`, `docker network disconnect`, `docker rm -f`, firewall or `netsh` changes, and never touch Jaeger or a container the user started. Outside the outage check, the only other stop is tear-down.
- If anything is quarantined or blocked, stop and report the path and threat name to the user. Do not retry, rebuild to get past the block, or work around it.

## Running it

Work through the whole of this file in order, **Set up → Traces → Metrics → Tear down**, and finish every checklist item. Verification is not done until each item is ticked or reported as failing. Do not ask before each step. Run every command directly (no loops, no `sleep`, no script), and report what each part showed as you go. Stop and wait for the user only:

- in set-up step 3, to approve the containers and the test app folder;
- when something is **not ready** (the broker still booting, the app not started, a trace or series not there yet): check once (`docker logs --tail 30 <name>` or one `curl.exe -s` of the readiness URL), say what you are waiting for, wait for "continue", then run the same single check again;
- before the optional outage check (see "Metrics"): offer it, and run it only on a yes;
- when anything fails, is blocked or is quarantined.

## Set up (ask first, then start)

0. **Check the toolchain:** the Ballerina distribution and JDK chosen in SKILL.md step 3 must be installed. If either is missing, stop and ask the user to install it. Never download or unpack a JDK or distribution, in Temp or anywhere, and never point `JAVA_HOME` at one you unpacked yourself.
1. **Check the engine:** `docker info`. If it fails (for example `//./pipe/docker_engine` not found), ask the user to start Rancher Desktop. Never start or install a container engine yourself, and never suggest Docker Desktop.
2. **Reuse what is running:** `docker ps` shows running containers and their published ports (4317, 16686, the broker's port). If the user already runs Jaeger or the broker, use it and leave it alone. If a port you need is taken by something that is not a container, do not look up which process holds it; tell the user the port and ask.
3. **Ask before starting anything:** list the containers you want to start (image with an exact tag, name, ports) and the test app folder you want to create (`<repo>/../obs-verify-app`), and wait for the user's yes. If the broker is a cloud service (an Azure namespace, AWS), ask the user for the connection details; put them only in the test app's `Config.toml`, never in the repository.
4. **Start only what was approved, marked as yours:** every container with `--rm`, a name starting with `obs-verify-`, `--label obs-verify=true`, and ports published on `127.0.0.1` only, for example
   `docker run -d --rm --name obs-verify-jaeger --label obs-verify=true -p 127.0.0.1:16686:16686 -p 127.0.0.1:4317:4317 jaegertracing/all-in-one:<exact-tag>`.
   Publish every port as `127.0.0.1:<port>:<port>`, and only the ports you need. Never use `:latest` or a range.
   This applies to the broker too (for example `obs-verify-solace`), with one difference: start the broker **without** `--rm`, because the outage check stops and starts it again, and a `--rm` container is deleted when it stops. Tear-down removes it. If the user prefers to start the broker themselves, give them the exact `docker run` command and wait for them to say it is running. Do not start a broker through the repository's test `docker compose` file during verification. If you must use it, list the compose project in the approval request and stop it with `docker compose -f <file> down` in tear-down.
   If you need a network, create it as `obs-verify-net` with the same label.
5. **Make the module available to the test app** through Ballerina's local repository. Build the connector with the repository's own build and the installed JDK (`./gradlew build -x test -x commitTomlFiles --no-scan`, see SKILL.md):
   - `--no-scan` on every Gradle command: repositories with the Develocity plugin otherwise upload a build scan to `gradle.com`, which sends build data off the machine without the user asking.
   - `-x test` skips the Ballerina integration tests, whose setup usually starts the repository's own `docker compose` broker (often `:latest`, ports on all interfaces), which clashes with the verification broker. Run the native unit tests on their own (`./gradlew :<module>-native:test -x commitTomlFiles --no-scan`).
   - Point `JAVA_HOME` at the installed JDK the distribution needs for these commands only, and pass `-Porg.gradle.java.installations.auto-download=false` so Gradle does not download a JDK itself.

   **Which `bal`:** every `bal` command in this file means the launcher of the distribution chosen in SKILL.md step 3, called by its full path, for example `C:\Program Files\Ballerina\distributions\ballerina-2201.14.2\bin\bal.bat` (Windows). The plain `bal` on the PATH (`C:\Program Files\Ballerina\bin\bal.bat`) runs the user's **default** distribution, which can be an older one. Do not run `bal dist use` to switch it: that changes the default for every project on the machine.

   In the connector's `ballerina/` folder:
   - If the Gradle build did not produce the `.bala` under `ballerina/build/bal_build_target/bala/`, run `bal pack --target-dir build/bal_build_target`. On Windows this is always the case for connectors: the Ballerina Gradle plugin runs `bal pack` for `connector = true` modules inside Docker, and on Windows that step produces no `.bala`.
   - In both cases, run `bal push --repository local <path-to-the-.bala-under-build/bal_build_target/bala>`, so the test app imports this build and not an older copy.

   Ballerina's own tools write the files. Do not copy, unzip or inspect jars or `.bala` files by hand, in `~/.ballerina` or anywhere, not even to check that the new code is in them. To confirm the test app uses this build, read the test app's `Dependencies.toml` after `bal run` (the module's entry shows the version and `repository = "local"`) and look for the new spans or `event_*` series in the results. After a code change, repeat this step, then rerun the app.
6. **Write the test app** in `<repo>/../obs-verify-app`: one client that sends, one listener, and one client that pulls and settles manually. Don't end `main()` with `runtime:sleep()`: listeners only start after `main()` returns. In its `Ballerina.toml`, depend on the local build:

   ```toml
   [[dependency]]
   org = "<org>"
   name = "<module>"
   version = "<version>"
   repository = "local"
   ```

7. `Config.toml` of the test app:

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
   host = "127.0.0.1"
   ```

   and `observabilityIncluded = true` under `[build-options]` in its `Ballerina.toml`, with `import ballerinax/jaeger as _;` and `import ballerinax/prometheus as _;`. Keep `agentPort = 4317` explicit: the extension's own default port is not 4317.

8. **Run the app** with `bal run` in `<repo>/../obs-verify-app`, using the full path of the distribution chosen in SKILL.md step 3 (for example `C:\Program Files\Ballerina\distributions\ballerina-2201.14.2\bin\bal.bat`, not the plain `bal` on the PATH; see "Which `bal`" in step 5). Start it as a background task of the Claude Code session (the Bash or PowerShell tool's background option), so you can read its output and stop that task later. Never start it with `java -jar`, `Start-Process`, `start`, `nohup` or `&`, and never start the jar in `target/bin/`.

Keep the test app outside the connector repository so it is never committed, in a sibling folder of the repository: `<repo>/../obs-verify-app`. Never put it in Temp, `%TEMP%`, `/tmp` or the Claude Code scratchpad, because running freshly built binaries from a temp folder is what endpoint protection flags. Ask the user before creating the folder (step 3).

## Reading the results

Run these directly and read the output, each **once**. Do not save them into a script file, wrap them in a loop, or repeat them on a timer; if a trace or series is missing, report it and wait for the user's "continue" before querying again. In Windows PowerShell, `curl` is an alias for `Invoke-WebRequest`: type `curl.exe`. Read the JSON output yourself; do not pipe it into `ConvertFrom-Json` loops or other parsing scripts.

The Jaeger query API depends on its major version. Tell it from the image in `docker ps` (`jaegertracing/all-in-one` is 1.x, `jaegertracing/jaeger` is 2.x). With `:latest` or an unknown image, run the 1.x services query once; a `404 page not found` means 2.x, so use the 2.x queries from then on.

| | Jaeger 1.x | Jaeger 2.x |
|---|---|---|
| Services Jaeger has seen | `curl.exe -s http://127.0.0.1:16686/api/services` | `curl.exe -s http://127.0.0.1:16686/api/v3/services` |
| Recent traces of one service | `curl.exe -s "http://127.0.0.1:16686/api/traces?service=<service>&limit=20"` | `curl.exe -s "http://127.0.0.1:16686/api/v3/traces?query.service_name=<service>&query.start_time_min=<UTC>&query.start_time_max=<UTC>&query.num_traces=20"` |

- The 2.x query needs a time window as RFC 3339 UTC (`2026-01-01T10:00:00Z`). Write the times into the URL from the app's start time; do not run a command just to compute them. Keep the window to this run: an earlier run of the same test app (same package name) has the same service name.
- 1.x returns Jaeger's own JSON (spans with `references`); 2.x returns OTLP JSON (`resourceSpans`, with `parentSpanId` and `links` on each span).
- Save a large trace response to a file in `<repo>/../obs-verify-app/results/` (outside the repository, never in Temp) and read it with `grep`, so it is queried only once.

Metrics: `curl.exe -s http://127.0.0.1:9797/metrics`, then search the output for `event_`, `requests_total` and `response_time_seconds`. The Prometheus reporter may show `-` in a label value as `_` (`destination_template="obs_queue"` for queue `obs-queue`) while spans keep the original name; that is the reporter, not the connector, so match both forms.

## Traces (Jaeger)

- [ ] A send followed by a listener delivery is **one trace**: the handler span is a child of the send span (one message per handler call), or the handler span carries links to each send (batch delivery). Check this for the **second and later** deliveries to the same listener too, not only the first.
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
- [ ] `event_links_active` reads 1 while connected and 0 after `close()`.
- [ ] Outage check (optional: offer it and run it only on a yes), in three steps. Wait for the user only where a step says so:
  1. `docker stop -t 30 <broker>` on the broker container you started, then read `/metrics` once. `event_links_active` reads 0 once an operation has noticed. If it still reads 1, say so and wait for "continue" before reading once more.
  2. `docker start <broker>`, then one `docker logs --tail 30 <broker>`. If the broker is not up yet, tell the user and wait for "continue".
  3. Read `/metrics` once: `event_links_active` reads 1 again.

  Use only `docker stop -t 30` and `docker start` for this. No `docker pause`, `kill`, `restart` or `network disconnect`, no `sleep`, no loop, and never on Jaeger or a container the user started.
- [ ] `requests_total` and `response_time_seconds` for the connector's client calls carry `module`, `protocol`, `type`, `destination_template`.
- [ ] Gauges without statistics are one series each, not twelve.

## Tear down (always)

Do this when verification ends, **also when it failed or was stopped half way**, before reporting the result:

1. Stop the test app by stopping the background task you started it as (the session's task stop), so port 9797 and the broker connections are released. Do not look up processes by name, command line or port, and do not use `Stop-Process`, `taskkill` or `kill` on a PID you found that way. If the task cannot be stopped, tell the user which terminal or task is still running and ask them to stop it (Ctrl+C).
2. Stop every container you started: `docker ps -q --filter label=obs-verify=true` → `docker stop <ids>` (`--rm` removes them). Then remove the broker container, which has no `--rm`: `docker rm <broker container>` (not `-f`; it is already stopped). Stop an approved compose project with `docker compose -f <file> down`. Remove `obs-verify-net` if you created it (`docker network rm obs-verify-net`).
3. Check: `docker ps -a --filter label=obs-verify=true` is empty, and no approved compose project is still up.
4. Leave alone: containers the user already had running, pulled images (they are reused next time; remove them only if the user asks), the module you pushed to the local repository (`~/.ballerina/repositories/local`), and the test app folder unless the user wants it deleted.
5. Tell the user what you stopped, that nothing of yours is left running, and where the test app folder and the local-repository copy of the module are.

## Dynatrace (optional)

- Spans arrive through OTLP. Filter with DQL, for example `fetch spans | filter \`event.outcome\` == "rejected"`.
- Classic Dynatrace only shows custom span attributes after they are allowed under Settings → Server-side service monitoring → Span attributes.
- The "Linked traces" tab only shows links across traces; links inside one trace are on the span itself.
