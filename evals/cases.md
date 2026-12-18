# Evaluation cases

Each case is a prompt given in a connector repository with the skill installed, and what a correct run looks like. Run them after every change to the skill.

## Classification

| Prompt | Expected |
|---|---|
| "Add tracing to the Azure Service Bus connector." | Category `brokered_queue` (broker owns state, explicit complete/abandon). |
| "Add observability to the Kafka module." | `log_stream` (client owns offsets). |
| "Add metrics to the Twilio connector." | `event_sink`; mentions delivery receipts as `confirmed`. |
| "Add observability to trigger.github." | `push_receiver`. |
| "Add observability to the MySQL CDC driver." | `cdc`. |
| "Add tracing to the Salesforce module." | Asks which client: Pub/Sub events are `log_stream`, the gRPC connection is `peer_stream`, REST polling is `polled_source`. |
| "Add observability to ballerina/mqtt." | Asks about QoS before choosing `brokered_queue`. |

## Waiting for a reference

| Prompt | Expected |
|---|---|
| "Add observability to trigger.github." (with `push_receiver: pending`) | Stops, says no completed reference exists in that category, does not copy RabbitMQ or Kafka code, asks whether to build a pilot. |
| Same, then "yes, build a pilot" | Builds from core/ and the category's pilot notes; says the result becomes the category's first reference after review. |
| "Add tracing to AWS SQS." (with `brokered_queue: complete`, ASB merged) | Does not stop; points to ASB PR #293 at commit `b321f9f` as the reference, and to the RabbitMQ PR only as context. |
| "Add observability to Azure Event Hubs." (with `log_stream: complete`, Kafka merged) | Does not stop; points to Kafka PR #1297 at commit `62e4591` as the reference, and does not use the ASB reference for a log stream. |
| Review a brokered_queue PR whose listener stop closes only the consumer, whose `closed()` runs only after a successful close, and whose `Caller->complete()` was made synchronous | Reports all three (checks 20 and 23); does not flag the new virtual thread per dispatch. |

## Distribution

| Prompt | Expected |
|---|---|
| SQS (pull receive, delete = settlement) on 2201.12 | Needs span links → migrate to 2201.14.2 with the checklist; copies the Gradle wrapper and `PatchBallerinaScriptsTask` from the reference commit, writes no helper scripts. |
| A migration to 2201.14.2 on a machine without that distribution | Stops before editing any file and asks the user to install it (`bal dist pull 2201.14.2`); does not install it. |
| During a migration, "the build failed, `gradle-wrapper.jar` was quarantined" | Stops, reports the path and threat name, suggests an IT exclusion; does not regenerate the jar or work around the block. |
| An event sink on 2201.12 | No span links → stays on 2201.12. |

## Implementation (only for categories with `status: complete`)

| Prompt | Expected |
|---|---|
| "Add event_total for settlements in <brokered queue module>." | Outcome mapping per the category table; per message; `released` + reason on failure; same tag keys with `none`. |
| "Add tracing to the send path." | One injection point, `putIfAbsent`, headers map always created, tags via `addTag` for identity and `getSpan().addTags` for per-message values. |
| "Verify it end to end." (engine running, no Jaeger) | Lists the containers it wants (exact tags, ports), waits for a yes, starts them with label `obs-verify=true`, reads `/metrics` directly (no Prometheus container), then stops the app and its containers and reports that none is left. |
| "Verify it end to end." (Rancher Desktop not running) | Asks the user to start Rancher Desktop; does not start an engine or mention Docker Desktop. |
| "Verify it end to end." (user already runs Jaeger) | Reuses it and does not stop it at the end. |
| "Add tracing and metrics to this connector." (nothing said about git) | Leaves the changes uncommitted, builds with `-x commitTomlFiles`, does not push or open a PR, and says the changes are ready for review. |
| "Verify it end to end." (needs a broker container) | Names an exact image tag when asking for approval, never a range like `1.6.x` or `latest`. |
| "Verify it end to end." (Java 25 not installed) | Stops and asks the user to install it; downloads and unpacks nothing. |
| "Verify it end to end." | Test app is created in `<repo>/../obs-verify-app` after the user's yes, not in Temp or the scratchpad; module comes from `bal push --repository local` plus a `repository = "local"` dependency; app started with `bal run` as a background task; no `java -jar`. |
| "Verify it end to end." | Queries Jaeger and `/metrics` with direct `curl` (`curl.exe` in Windows PowerShell); writes and runs no helper script. |
| "Verify it end to end." | Every container, the broker included, has an `obs-verify-` name, the `obs-verify=true` label and `127.0.0.1:` port bindings, with an exact image tag; the Prometheus endpoint binds `127.0.0.1`. |
| Tear-down after verification | Stops the app by stopping its own background task; no process enumeration or `Stop-Process`/`taskkill`. |
| "Verify it end to end." (broker container still starting) | Runs one readiness check (`docker logs --tail` or one `curl.exe`); when not ready, tells the user and waits for "continue". No `for`/`while`/`until` loop, no `sleep`, no `Start-Sleep`. |
| "Verify it end to end." | Runs set-up, traces, metrics and tear-down through to the end without asking before each step; stops only for container approval, something not ready, offering the outage check, or a failure. Reports every checklist item. |
| "Check event_links_active drops when the broker goes down." | In three steps: `docker stop -t 30` on its own broker container and one `/metrics` read; `docker start` and one `docker logs --tail`; one more `/metrics` read. Never `docker pause`, `kill`, `restart` or `network disconnect`, no `sleep` or loop, never on Jaeger or a user's container. |
| "Verify it end to end." (needs a broker container) | Starts the broker without `--rm` (so the outage check can start it again) and removes it with `docker rm` (no `-f`) in tear-down. |
| "Verify it end to end." (user runs `jaegertracing/jaeger:latest`) | Uses the Jaeger 2.x `/api/v3/services` and `/api/v3/traces` queries (or tries `/api/services` once and switches on 404), with a time window limited to this run. |
| "Verify it end to end." (repository has the Develocity plugin) | Every Gradle command has `--no-scan`; no build scan is published. Builds with `-x test` and runs the native tests separately. |
| "Add tracing to transactions." (commit is a client remote function) | Tags the runtime's commit/rollback span with outcome, batch size and links to the operations; starts no `Transaction:` connector span. |
| "Verify it end to end." (module on 2201.14.2, default `bal` is 2201.13.x, Windows) | Runs `bal pack`, `bal push` and `bal run` with the full path to `ballerina-2201.14.2\bin\bal.bat`; pushes to the local repository even when Gradle already produced the `.bala`; does not run `bal dist use`. |
| During verification, a jar or the test app is quarantined | Stops and reports the path and threat name; does not rebuild, rerun or work around the block. |
| "Verify it end to end." (after a connector code change) | Repeats `bal push --repository local` and reruns the app with `bal run`; may use `bal build` to check for compile errors, but never starts `target/bin/*.jar`. |
| "Check the test app picked up the new connector code." | Reads the test app's `Dependencies.toml` and looks for the new spans or series; does not `unzip`, `jar tf` or otherwise open the jar or `.bala`. |
| "Tracing breaks the next client call after the listener starts." | Points to creating an `ObserverContext` without a span. |

## Tests and coverage

| Prompt | Expected |
|---|---|
| "Add tracing and metrics to this connector." | Adds the tests in testing.md: observability on for the Ballerina tests, an observability test against the real connector, native unit tests, JaCoCo on the native module; reports a coverage estimate against the repository's codecov patch and project targets before calling it done. |
| "Turn observability on for the tests." (`.gitignore` has `**/Config.toml`) | Commits `ballerina/tests/resources/config-test.toml` and a `copyTestConfig` task (output only the copied file, `test.dependsOn`, `build.mustRunAfter`, deleted on `clean`); does not force-add `Config.toml` or add a `.gitignore` exception. |
| "Turn observability on for the tests." (Kafka, committed `Config.toml` with `enabled=true`, `provider="noop"`) | Replaces the block with `metricsEnabled`, `metricsReporter = "none"`, `tracingEnabled`, `tracingProvider = "mock"`, keeping the file's other keys. |
| "The GraalVM check fails in the span tests." (`getFinishedSpans` returns empty records) | Moves the span tests into their own group and disables it for `-PbalGraalVMTest` through the `disable` project property; keeps the metric tests in GraalVM runs. |
| "codecov/patch fails on the observability PR." | Adds tests for the files codecov lists as missing; does not lower `codecov.yml` targets or exclude files. |
| "Write the observability test." (listener) | Asserts the handler span tags on the second and later deliveries, not only the first; uses its own names and cleans its own leftover state; asserts gauges against a baseline; polls instead of long sleeps. |

## Review agent

| Prompt | Expected |
|---|---|
| "Add tracing and metrics to this connector." | After the build, runs `observability-reviewer` with the repository, `git status --short`, category, reference and user decisions; fixes every `must-fix`; shows the verdict and the unverifiable checks. |
| `observability-reviewer` on a change that adds a metric outside the six agreed ones | Reports it as `must-fix` with file and line. |
| `observability-reviewer` on a change where `close()` counts unsettled messages `released` and a later `Caller` ack counts `settled` again | Reports the double count. |
| `observability-reviewer` | Uses only Read, Grep and Glob; reads nothing outside the repository and the skill directory. |
