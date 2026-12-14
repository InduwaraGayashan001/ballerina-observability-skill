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
- Add the `PatchBallerinaScriptsTask` (sets `JAVA_HOME` to the Java 25 toolchain in the unpacked distribution's scripts) and `build.dependsOn patchBallerinaScripts`, `test.dependsOn patchBallerinaScripts`. Copy it from the ASB reference (ballerina-platform/module-ballerinax-asb at `b321f9f`).

`build-config/resources/Ballerina.toml`
- `distribution = "2201.14.2"`; every `[platform.java21...]` → `[platform.java25...]`.
- Do not edit `ballerina/Ballerina.toml` or `Dependencies.toml`; the build regenerates them, and they are committed as generated.

CI
- Both `pull-request-build-template.yml@main` and `pr-build-connector-template.yml@main` pick the JDK from `ballerinaLangVersion` (minor 14 or later → Java 25). Use `@main`, not a migration branch.

Toolchain (check before editing anything)
- 2201.14.2 installed (`bal dist list`, or `C:\Program Files\Ballerina\distributions\ballerina-2201.14.2`) and a Java 25 JDK. If either is missing, ask the user to install it (`bal dist pull 2201.14.2`, a Temurin 25 JDK); do not install it yourself.

Endpoint protection
Developer machines may run SentinelOne or similar behavioural protection. These steps of the migration look like malware to it, so do them this way:
- **What you change vs. what the tools make:** you edit text files only (`gradle.properties`, `gradle-wrapper.properties`, `settings.gradle`, the `build.gradle` files, `build-config/resources/Ballerina.toml`, sources). Jars, `.bala` files and the unpacked distribution are produced by running `./gradlew build` or `bal pack`, never written by you.
- **Gradle wrapper:** changing `distributionUrl` and `distributionSha256Sum` in `gradle-wrapper.properties` is enough; the existing `gradlew` then downloads and verifies the new Gradle on the next build. Leave `gradlew`, `gradlew.bat` and `gradle-wrapper.jar` as they are. If they must be refreshed, copy them byte for byte from the reference commit or let `./gradlew wrapper` write them (that is Gradle's own jar, with a hash known everywhere). Never create, edit or download a wrapper jar any other way: a jar with an unknown hash is a common quarantine.
- **`PatchBallerinaScriptsTask`:** it rewrites the `bal` launcher scripts inside the unpacked distribution under `build/`, which behavioural detection can read as tampering with an executable. Copy the task unchanged from the reference so the change is the same one already used in other repositories, and never point it at the installed distribution under `Program Files`. If the patched scripts are quarantined, tell the user; the fix is an IT exclusion for the repository's `build/` folder, not a different patch.
- **No helper scripts:** edit files with the editor tools and run commands directly. Do not write Python, PowerShell or shell scripts to `%TEMP%` (or anywhere) and execute them to change the repository.
- **Build output:** keep it under `build/` (Gradle) and `build/bal_build_target` (`bal pack`). Do not leave IDE output such as `native/bin/` or copy jars elsewhere.
- **If something is quarantined:** stop and report the file path and threat name to the user. Do not restore it, rebuild it to get past the block, or suggest disabling protection.

Local build pitfalls
- Build with `-x commitTomlFiles`: otherwise the build makes a local `[Automated]` commit of the toml files.
- Build with `--no-scan`: repositories with the Develocity plugin otherwise publish a build scan to `gradle.com` on every build.
- Set `JAVA_HOME` to the JDK the distribution needs (Java 25 for 2201.14.x) **for the Gradle command itself**, not only for `bal pack` (`JAVA_HOME="<jdk25>" ./gradlew build ...`, or `$env:JAVA_HOME` in the same PowerShell call). The Ballerina steps inside the build run `bal` with that `JAVA_HOME`; with a user default of Java 21 they fail with `UnsupportedClassVersionError` (class file version 69 vs 65). Set it per command; never change the user's global `JAVA_HOME`.
- A repository whose `.gitattributes` does not set `* text eol=lf`, checked out with `core.autocrlf=true`, fails checkstyle on every Java file (`NewlineAtEndOfFile`). Set `core.autocrlf=input` **before** cloning (`git clone -c core.autocrlf=input ...`). Changing it after the checkout does not rewrite the files already there; to fix an existing clone, restore only unchanged files from git, and never with a command that also resets the working tree's changes (`git checkout -- .`, `git reset --hard`). File names may contain spaces: pass lists NUL-separated (`git ls-files -z`, `xargs -0`).
- Connector builds run `bal pack` inside the `ballerina/ballerina:<version>` Docker image. If the image cannot be pulled, **or on Windows, where that Docker step produces no `.bala`** (the build then fails with `FileNotFoundException: ...\build\bal_build_target\bala`), run the same `bal pack --target-dir build/bal_build_target` in `ballerina/` with the local 2201.14.2 by its full path (`C:\Program Files\Ballerina\distributions\ballerina-2201.14.2\bin\bal.bat`, not the plain `bal`, which runs the user's default distribution) and `JAVA_HOME` set to Java 25, then rerun the Gradle build, which picks up that `.bala`. Do not run `bal dist use` to change the user's default.
- Examples are compiled by the `bal-scan` job too; update them for API changes in dependencies (for example websubhub 1.17 error constructors need `statusCode`).
