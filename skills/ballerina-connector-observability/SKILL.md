---
name: ballerina-connector-observability
description: Adds or reviews observability (distributed tracing spans, trace-context propagation, span links and the event_* metrics) in a Ballerina event connector's native Java code. Use when working in a module-ballerinax-* or module-ballerina-* repository and the task is to add tracing, add metrics, align a connector with the Observability Standard for Event Integrations, decide which connector category a module belongs to, or decide whether a module must move to Ballerina 2201.14.2 for span links.
---

# Ballerina connector observability

Every event connector publishes the same metric names and the same tag vocabulary, so one dashboard and one trace query cover all of them. The way to get there is to copy the shape of a **completed reference implementation in the same category**, not to design from scratch.

Follow the five steps in order. Do not skip step 2.

## Step 1: classify the connector

Read [categories.md](categories.md) and place the connector in exactly one of the seven categories. Decide by who owns the progress state and how events flow, never by vendor or domain. State the category and the one-line reason to the user before going further.

If a module does two different things (for example a Salesforce module with a REST poller and a Pub/Sub stream), classify each client or listener separately.

## Step 2: find the completed reference

Open [registry.yaml](registry.yaml) and look up the category.

- `status: complete`: open `categories/<category>.md` and the reference code it links to. The links are pinned to merged commits; read the real code at those links before writing anything.
- `status: pending`: **stop.** Tell the user that no module in this category has a merged observability implementation yet, name the candidate listed in the registry, and ask how to proceed. Do not borrow the design of another category on your own: hook points, settlement and span structure differ between categories. Continue only if the user explicitly asks for a **pilot**. A pilot is built from [core/metrics.md](core/metrics.md), [core/tracing.md](core/tracing.md) and the category's obligations in `categories/<category>.md`, and is reviewed as the category's first reference.

An `also_complete` entry is another merged implementation in the category: read it for what the main reference does not cover (the category file says what to take from it). Where it differs from the main reference, the main reference wins.

An `in_progress` entry is someone's open branch. It is useful for context but it is not a reference: it can still change in review.

## Step 3: choose the Ballerina distribution

Apply the rule in [core/versioning.md](core/versioning.md):

- The connector **needs span links** (pull receive, batch delivery, settlement or transaction linked back to messages, batch publish): build against **2201.14.2 / Java 25** and migrate the repository with the checklist in that file.
- It **does not need span links**: stay on the repository's current distribution. Every other runtime API used by the reference code exists back to 2201.12.0.

The registry records `needs_span_links` per category; confirm it against the connector's actual API.

Then check that the toolchain for the chosen distribution is on the machine, **before changing any file**:

- the Ballerina distribution: `bal dist list` shows it, or `C:\Program Files\Ballerina\distributions\ballerina-<version>` (Windows) exists;
- the JDK it needs: Java 25 for 2201.14.x, Java 21 for 2201.12.x/2201.13.x.

If either is missing, stop and ask the user to install it (for example `bal dist pull 2201.14.2`, or a Temurin 25 JDK). Do not download or install a distribution, JDK or Gradle yourself.

## Step 4: implement

- Metrics: [core/metrics.md](core/metrics.md) (generic) + the category file (which stages, outcomes and in-progress kinds apply, and where the hooks go).
- Tracing: [core/tracing.md](core/tracing.md) (generic) + the category file (span structure for this category).
- Put the code in `native/src/main/java/<package>/observability/`. Name classes after the reference (`<Module>EventObserver`, `<Module>MetricsUtil`, `<Module>TracingUtil`, `<Module>SpanLink`, ...).
- Add the tests in [testing.md](testing.md), so codecov's patch and project targets pass:
  - observability turned on for the Ballerina tests (`ballerina/tests/Config.toml`, or a committed `tests/resources/config-test.toml` that the build copies in when `Config.toml` is git-ignored);
  - an observability test that drives the real connector and asserts the `event_*` series, their tag sets, the gauges, the spans on every delivery (not only the first) and the failure paths, with the span tests left out of GraalVM runs;
  - native unit tests (TestNG) for the pure logic: outcome mapping, server parsing, header injection (a user-set header wins, the map is created when absent) and extraction, tracking limits, the span-link cap and fallback, and a settlement after `close()`; with a JaCoCo XML report on the native module.
- Update the changelog under Added / Changed / Fixed.
- **Review:** once it builds, run the `ballerina-connector-observability:observability-reviewer` agent. Give it the repository path, the output of `git status --short`, the category, the registry's reference entry and any decisions the user made. It is read-only and has not seen your reasoning. Fix every `must-fix`, decide on each `should-fix` (fix it or tell the user why not), and show the user its verdict and the checks it could not verify, so verification covers them.

## Step 5: verify

Run the checks in [verification.md](verification.md) against a real broker or service with tracing and metrics enabled. A change is not done until the trace shape and every `event_*` series have been seen in Jaeger and on the Prometheus endpoint, the full test suite passes with observability on, and the coverage estimate in [testing.md](testing.md) ("Measuring coverage") is above the repository's codecov patch and project targets. Never lower a codecov target or exclude files to get there. After a pull request is pushed, check its `codecov/patch` and `codecov/project` checks and add tests for the files codecov lists as missing.

- No Prometheus server is needed: the test app serves `/metrics` itself. Jaeger and the broker run as containers.
- Ask the user before starting any container; if the container engine is not running, ask them to start Rancher Desktop.
- The endpoint-protection rules hold for verification too; see "Endpoint protection" in [verification.md](verification.md). In short: the test app lives in `<repo>/../obs-verify-app`, never in Temp or the scratchpad; run it only with `bal run` from the installed distribution, as a background task of the session, never with `java -jar` or a JDK you downloaded, and never by starting the jar `bal build` leaves in `target/bin/`; query Jaeger and `/metrics` with direct `curl`, never through a script you wrote; publish ports on `127.0.0.1` only; never write wait or poll loops or use `sleep` (check once, then ask the user to say "continue"); for the outage check take the broker down only with `docker stop -t 30` and bring it back with `docker start`, each run once, on your own broker container (never `docker pause`, `kill`, `restart` or `network disconnect`).
- Run all of [verification.md](verification.md) through to tear-down without asking before each step; stop only for container approval, for something that is not ready yet, before the optional outage check, and on any failure.
- When verification ends, successful or not, stop the test app by stopping its background task (never by finding and killing processes), stop every container you started (label `obs-verify=true`), and confirm none is left. Never stop containers you did not start.

## Rules that apply everywhere

- Metric and tag names come from the Kafka reference implementation (ballerina-platform/module-ballerinax-kafka#1297, merged at `62e4591`). Where the design document disagrees with the Kafka code, the Kafka code wins.
- Observability must never break messaging: wrap every observability call in `try { ... } catch (Throwable t) { log.debug(...) }`.
- Observability must never change message handling, on or off: no new nack or reject to count a message, no synchronous settlement where it was asynchronous, no new routing of errors. The new virtual thread per dispatch is the one allowed change, and it rethrows everything unchanged (core/tracing.md).
- Close accounting (`closed()`, `linkClosed()`, releasing in-flight events) runs in a `finally`, and every link registered has a path that closes it (core/metrics.md).
- Keep the PR to observability and what it needs (the distribution move, its tests). Regenerated examples, persist code and unrelated dependency bumps go in a separate PR. When examples move to a new platform (`platform.java25`), move their `distribution` too. Base the branch on the repository's default branch unless the user names another.
- Gate tracing on `ObserveUtils.isTracingEnabled()` and metrics on `ObserveUtils.isMetricsEnabled()`.
- Never create a new `ObserverContext` that has no span (see core/tracing.md).
- Per-message values (message id, offset, lock token, key) go on spans only, never on metric tags.
- On a runtime that lacks a feature, degrade silently. Do not log a version warning; document the minimum distribution instead.
- Never hand-edit `Dependencies.toml` or the generated `ballerina/Ballerina.toml`; change `build-config/resources/Ballerina.toml` and let the build regenerate them.
- Do not commit, push, or open a pull request unless the user asks for it. Leave the changes in the working tree for the user to review. Never let the build commit for you either: build with `-x commitTomlFiles`. Never let it publish either: add `--no-scan` to every Gradle command, so no build scan goes to `gradle.com`.
- Work so endpoint protection (SentinelOne and similar) has nothing to flag; see "Endpoint protection" in [core/versioning.md](core/versioning.md). In short: edit only text files (build scripts, properties, toml, Java, Ballerina) and edit them with the editor tools, never by writing a script to a temp folder and running it; never write or download a binary (jar, `.bala`, wrapper jar) yourself, binaries come only from running the build tools or are copied unchanged from the reference; keep all build output under the repository's `build/` folders. If a file is quarantined, stop and tell the user its path and the threat name. Do not restore it, recreate it, or work around the block.
