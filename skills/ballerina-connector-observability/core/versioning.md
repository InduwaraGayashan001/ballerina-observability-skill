# Which Ballerina distribution to build against

## The rule

| The connector needs span links? | Do this |
|---|---|
| **Yes** | Build against **2201.14.2** (Java 25). Migrate the repository with the checklist below before writing observability code. |
| **No** | Stay on the repository's current distribution. Do not migrate just for observability. |

A connector needs span links when any of these exist in its API:

- a client **pull** (`receive`, `poll`, `consume`): the receive span already has a parent, so it links to the messages;
- **batch delivery** to a handler: one handler span, many publishers;
- **settlement** (`ack`, `complete`, `commit`) that should point back to the messages it settles;
- **transactions** whose commit or rollback should point to the operations inside;
- **batch publish** where each message has its own creation context.

A connector that only receives one event per handler call with no explicit settlement, or only sends, does not need links.

The registry's `needs_span_links` gives the category default. Confirm it against the module's actual API: a brokered-queue client without a pull API or settlement would not need links.

## Runtime API availability

Checked with `javap` against `bre/lib/ballerina-rt-<version>.jar` of each distribution:

| API | 2201.12.0 | 2201.13.x | 2201.14.0 / 14.1 | 2201.14.2 |
|---|---|---|---|---|
| `ObserveUtils.isTracingEnabled`, `isMetricsEnabled`, `getObserverContextOfCurrentFrame(Environment)` | yes | yes | yes | yes |
| `ObserverContext.addTag`, `getAllTags`, `setSpan`, `addProperty` | yes | yes | yes | yes |
| `ObservabilityConstants.KEY_OBSERVER_CONTEXT`, `PROPERTY_TRACE_PROPERTIES` | yes | yes | yes | yes |
| `BSpan.start(parent, service, operation, isClient)`, `start(traceMap, ...)` | yes | yes | yes | yes |
| `BSpan.extractContextAsHttpHeaders`, `addTag(s)`, `setStatus(StatusCode)`, `finishSpan` | yes | yes | yes | yes |
| `MetricRegistry.counter`, `gauge(MetricId, StatisticConfig...)`, `unregister` | yes | yes | yes | yes |
| `BSpan.addLink(traceMap[, attributes])`, `ObserveUtils.addLinkToSpan(...)` | no | no | no | **yes** |

Everything except span links works from 2201.12.0. Code that calls `addLink` must compile against 2201.14.2; the `NoSuchMethodError` fallback in core/tracing.md only protects a module built on 14.2 that later runs on a runtime without the method.

Re-run the check for a new distribution:

```bash
JAVAP=<jdk-25>/bin/javap
JAR=<ballerina-home>/distributions/ballerina-<version>/bre/lib/ballerina-rt-<version>.jar
$JAVAP -cp "$JAR" io.ballerina.runtime.observability.tracer.BSpan io.ballerina.runtime.observability.ObserveUtils \
  | grep -E 'addLink|extractContextAsHttpHeaders|BSpan start|getObserverContextOfCurrentFrame'
```

## Migration checklist: 2201.14.2 and Java 25

Done in this form for RabbitMQ, Kafka and Azure Service Bus.

`gradle.properties`
- `ballerinaLangVersion=2201.14.2`; bump the module's minor version.
- `ballerinaGradlePluginVersion=4.0.0`, `spotbugsPluginVersion=6.5.1`, `releasePluginVersion=3.1.0`.
- Add `jacocoVersion=0.8.14` and `openTelemetryVersion=1.65.0`.
- Stdlib versions to the 2201.14.2 line where the module lists them (`observeVersion=1.8.0`, `observeInternalVersion=1.8.0`, ...).

`gradle/wrapper/gradle-wrapper.properties`
- `gradle-9.5.1-bin.zip`, plus `distributionSha256Sum=bafc141b619ad6350fd975fc903156dd5c151998cc8b058e8c1044ab5f7b031f`.

`settings.gradle`
- `com.gradle.enterprise` → `id "com.gradle.develocity" version "3.19.2"`; block `gradleEnterprise` → `develocity`; `termsOfServiceUrl/Agree` → `termsOfUseUrl/Agree`.

Root `build.gradle`
- `jacoco { toolVersion = jacocoVersion }` under `apply plugin: 'jacoco'`.
- In `subprojects`: `plugins.withId('java') { java { toolchain { languageVersion = JavaLanguageVersion.of(25) } } }`.
- `task build {` → `tasks.named('build') {`.

`build-config/checkstyle/build.gradle`
- `dest buildDir` → `dest layout.buildDirectory.get().asFile`; `file("$project.buildDir/x.xml")` → `layout.buildDirectory.file("x.xml")`.

`native/build.gradle`
- `compileOnly group: 'io.opentelemetry', name: 'opentelemetry-api', version: "${openTelemetryVersion}"`.
- `$buildDir` paths → `layout.buildDirectory...`; spotbugs `reports { html.enabled }` → `html.required`.
- For native tests: `testImplementation` TestNG, `test { useTestNG() }`, `checkstyleTest.dependsOn(":checkstyle:downloadCheckstyleRuleFiles")`.

`ballerina/build.gradle`
- `ballerina { platform = 'java25' }`; connectors: `isConnector = true` → `connector = true`.
- `project.exec` / `exec` → an injected `ExecOperations` (`abstract class BallerinaExecHelper { @Inject abstract ExecOperations getExecOperations() }`, `project.objects.newInstance(BallerinaExecHelper)` outside `doLast`).
- Add the `PatchBallerinaScriptsTask` (sets `JAVA_HOME` to the Java 25 toolchain in the unpacked distribution's scripts) and `build.dependsOn patchBallerinaScripts`, `test.dependsOn patchBallerinaScripts`. Copy it from the Kafka or RabbitMQ repository.

`build-config/resources/Ballerina.toml`
- `distribution = "2201.14.2"`; every `[platform.java21...]` → `[platform.java25...]`.
- Do not edit `ballerina/Ballerina.toml` or `Dependencies.toml`; the build regenerates them, and they are committed as generated.

CI
- Both `pull-request-build-template.yml@main` and `pr-build-connector-template.yml@main` pick the JDK from `ballerinaLangVersion` (minor 14 or later → Java 25). Use `@main`, not a migration branch.

Local build pitfalls
- Build with `-x commitTomlFiles`: otherwise the build makes a local `[Automated]` commit of the toml files.
- A repository without `.gitattributes` checked out with `core.autocrlf=true` fails checkstyle on every Java file (`NewlineAtEndOfFile`). Use `core.autocrlf=input` for that clone.
- Connector builds run `bal pack` inside the `ballerina/ballerina:<version>` Docker image. If the image cannot be pulled, run the same `bal pack --target-dir build/bal_build_target` with a locally installed 2201.14.2 and `JAVA_HOME` set to Java 25.
- Examples are compiled by the `bal-scan` job too; update them for API changes in dependencies (for example websubhub 1.17 error constructors need `statusCode`).
