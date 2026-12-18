# Testing and code coverage

The connector repositories run codecov on every pull request, with a **patch** target (the coverage of the lines the PR changes, usually about 80%, from the base branch) and a **project** target (`codecov.yml`, usually 80%). Observability code that only runs when observability is turned on gets **no coverage at all** from the existing tests: they run with observability off, so every `ObserveUtils.isMetricsEnabled()` / `isTracingEnabled()` check is false. An observability PR then fails codecov even when every unit test passes (CDC: 16% patch coverage before the tests below, 84% after).

A change is not ready for a pull request until the tests below exist and pass, and the coverage estimate in "Measuring coverage" is above the repository's targets. Never lower a codecov target, exclude files from coverage, or write tests that only execute code without asserting what it did.

## Where coverage comes from

- `bal test --code-coverage` (the Ballerina Gradle plugin's `testCoverageParam`, `--includes=<native package>.*`) measures the Ballerina tests **and** the connector's native Java classes they run. This is where most observability coverage comes from.
- Native TestNG tests count only if `native/build.gradle` writes a JaCoCo XML report. The shared PR workflow uploads with `codecov-action`, which picks up every coverage XML it finds; it does not run JaCoCo for you.

## 1. Turn observability on for the Ballerina tests

```toml
[ballerina.observe]
metricsEnabled = true
metricsReporter = "none"
tracingEnabled = true
tracingProvider = "mock"
```

`metricsReporter = "none"` keeps metrics in memory (read them with `observe:getAllMetrics()`); `tracingProvider = "mock"` keeps finished spans in memory (read them with `mockextension:getFinishedSpans(<service name>)`, which needs `import ballerina/observe.mockextension;` in a test file).

Where the block goes depends on the repository:

- **`ballerina/tests/Config.toml` is committed** (Kafka, RabbitMQ, WebSocket): add the block there, keeping its other keys. Replace an old-style block (`enabled=true`, `provider="noop"`) with the one above.
- **`.gitignore` ignores `**/Config.toml`** (CDC, Solace): do not force-add it and do not add a `.gitignore` exception. Commit `ballerina/tests/resources/config-test.toml` and let the build copy it in before the tests (the same pattern as module-ballerinax-solace's test credentials). Declare only the copied file as the task's output, otherwise Gradle reports that the `build` task uses an output of this task without a dependency:

  ```groovy
  tasks.register('copyTestConfig') {
      description = 'Copies the test configuration to tests/Config.toml, from which bal test reads it.'
      def source = file("${project.projectDir}/tests/resources/config-test.toml")
      def target = file("${project.projectDir}/tests/Config.toml")
      inputs.file(source)
      outputs.file(target)
      doLast { target.text = source.text }
  }
  test.dependsOn "copyTestConfig"
  build.mustRunAfter "copyTestConfig"
  // in the existing clean { } block:
  //     delete 'tests/Config.toml'
  ```

  If the existing tests already read configurable values, put them in `config-test.toml` too. Start the file with a comment saying the build copies it, and that running `bal test` outside Gradle needs one Gradle test run first.

The block applies to the **whole** Ballerina test run, so every existing test now runs with observability on. That is intended: the existing suite then also shows that observability does not change behaviour. The whole suite must still pass. No Ballerina test exercises observability-off any more; the native unit tests cover the disabled paths.

The import of `observe.mockextension` adds `observe` modules to `ballerina/Dependencies.toml` when the build regenerates it. Keep those. If the local build also changed unrelated versions in that file (for example downgraded a dependency because of what is in the local repository), leave those lines out of the commit: restore the committed lines.

## 2. An observability test against the real connector

Write `ballerina/tests/observability_test.bal` (same license header and conventions as the other tests, its own test group) that drives the connector through the repository's existing test infrastructure (its broker container, embedded server or mock) and asserts what the observability code produced. Read the connector's observability classes for the exact names and values.

Assert:

- [ ] `event_total`: the stages, outcomes and reasons per message (send 3, see 3), and per event type where the connector has one. Assert **every** outcome the code can emit (for a broker: accepted, rejected, released, a failed publish, `ack_failed`, `commit_failed`, a multiple acknowledgement, and the auto-ack listener's settlement), not only the happy path.
- [ ] **Every** `event_*` metric the connector emits has **exactly** its tag set from the code (not only `event_total`), and no event-scoped tag (`event.id`, `event.position`, `event.size`, `event.created`, keys, offsets) appears on any metric.
- [ ] `event_bytes_transferred_total` inbound/outbound is above zero; `event_databinding_duration_seconds` has a sample per handler, with the binding failure's `error.type`.
- [ ] Gauges return to their baseline: `event_inprogress` after settlement and after stop, `event_links_active` up while running and down after `gracefulStop`/`close`/`disconnect`, for **every** link the connector registers (a listener, a client, and any extra connection such as a topic's send connection). Where the infrastructure allows, also after the connection is lost (in-flight released, link down).
- [ ] `requests_total` for the handler and client calls carries `module`, `protocol`, `type`, `destination.template` and `host`.
- [ ] Spans: handler spans carry the connector's tags **on every delivery, not only the first** (see "Call the service method from a fresh strand context" in [core/tracing.md](core/tracing.md); CDC's handler spans had the tags only on the first event of each Debezium thread until its dispatch moved to a new virtual thread per call). Check parent/child or links as the category file defines.
- [ ] Failure paths: no matching handler, a payload that cannot be bound, a handler that returns an error, a handler that panics, `onError`, a failed settlement (acknowledge, commit), a failed publish, each with the outcome and error tags the code emits. All four brokered_queue PRs reviewed in December 2026 missed most of these, and each had a gauge leak that one of them would have caught.

Make the test robust:

- Use its own names (engine, topic, queue, table, port, files) and delete its own leftover state (offset files, queues) at the start, so a killed earlier run cannot break it.
- Gauges and counters are shared by everything in the test process. Assert against a baseline read before the test, or filter by tags only this test produces.
- Poll for a condition with a timeout; do not use fixed long sleeps.
- Ballerina Scan (run on every PR) flags parameters that a function never uses. In test services, leave out optional parameters you do not need (for example `tableName`) and use the payload parameters (count a row only if it reached the handler, record what a binding-failure handler received and assert it received nothing).
- Never write an assertion that cannot fail, such as `stopped is () || stopped.message().length() > 0`, or `inflight() == 0` on an observer whose metrics are off. If the result may legitimately be either, assert the observability effect (the gauge, the series) instead.
- The mock tracer does not propagate context, so a Ballerina test cannot prove parent/child or links; match spans by `event.id` there, cover propagation in native tests, and leave the shape to verification in Jaeger. Say in the test which assertions Jaeger has to make.
- Prove the test catches what it is meant to: if it guards a bug fix, revert the fix temporarily and check that the test fails.

### GraalVM

The GraalVM workflow (`build-with-bal-test-graalvm.yml`, `./gradlew build -PbalGraalVMTest`) runs the same Ballerina tests in a native image, where the mock tracer cannot return spans: `getFinishedSpans` gives empty records and the conversion to `Span[]` fails. Put the tests that read spans in their own group and leave it out of GraalVM runs. The Ballerina Gradle plugin passes the project property `disable` to `bal test` as `--disable-groups`:

```groovy
// The mock tracer cannot return spans in a GraalVM native image, so the tests that read spans run on the JVM only.
if (project.hasProperty('balGraalVMTest')) {
    def disabledGroups = [project.findProperty('disable'), 'observability-spans'].findAll { it }.join(',')
    project.ext.set('disable', disabledGroups)
}
```

The metric assertions still run in GraalVM; the span assertions run in the JVM build, which is the one codecov measures.

## 3. Native unit tests and JaCoCo

Native TestNG tests cover what an integration test cannot reach: outcome and error mapping, server/host parsing, header injection and extraction, tracking limits, the span-link cap and fallback, settlement after `close()`, a close that throws (the link and in-flight still released), disabled observers (they tag nothing, and are still shared with a `Caller`), and the dispatch helper (a new thread per call, results and every throwable returned unchanged, interrupts).

Native tests usually run with metrics off, so the registry receives nothing and the outcome passed to `settled(...)` is invisible. Bookkeeping counts alone (`inflight()`) do not show that the right outcome or reason was recorded. Either turn metrics on for those tests and read the registry, or assert outcomes in the Ballerina observability test.

If `native/build.gradle` has no JaCoCo, add it so codecov receives these tests too (use the repository's `jacocoVersion` property if it has one):

```groovy
plugins {
    id 'jacoco'
}

jacoco {
    toolVersion = "${project.jacocoVersion}"
}

jacocoTestReport {
    dependsOn test
    reports {
        xml.required = true
    }
}

test.finalizedBy jacocoTestReport
```

## Measuring coverage

Before the pull request, run the full build with tests (`./gradlew build -x commitTomlFiles --no-scan`, plus the repository's usual exclusions) and read the reports the build wrote:

- Ballerina tests (including the native classes they ran): `ballerina/target/report/` (`coverage-report.xml`, and the HTML report).
- Native unit tests: `native/build/reports/jacoco/test/` (`jacocoTestReport.xml` and `html/`).

Check every observability class and every other class the PR changed: estimate the share of the changed lines that are covered, counting a line with a partly covered branch as not covered (codecov counts partials against the patch). Aim above the patch target with a margin, and keep the project at or above its target. Read the reports directly; do not write scripts to compute it (see "Endpoint protection" in [core/versioning.md](core/versioning.md)).

After the PR is pushed, check the `codecov/patch` and `codecov/project` checks and the codecov comment on the PR. Its "Files with missing lines" table shows where to add tests if a target is still missed.

## Tests that fail for other reasons

If a test fails on your machine, check whether it also fails without your change (revert it locally, or run the base branch) before blaming the observability code, and say so in the report. Platform-specific failures (for example compiler-plugin tests that compare generated text on Windows) and flaky broker restarts exist in some repositories; report them, do not paper over them.
