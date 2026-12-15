# cdc: change-log tailers

MySQL, PostgreSQL, SQL Server and Oracle CDC (`ballerinax/cdc` and its drivers).

An embedded Debezium engine reads the database log: a snapshot phase, then a streaming phase. The only category whose backlog is measured in seconds rather than messages.

## Reference

**Status: pending.** No module in this category has a merged observability implementation, and none is in progress. Follow SKILL.md step 2: stop and ask the user. Build a pilot only when asked; the pilot becomes this category's first reference once it is merged.

## Distribution

Span links: unknown. Decide with the pilot: if transaction batches are delivered to one handler call, the handler span needs links (2201.14.2); if each change is its own handler call with no settlement, it does not.

## Starting points for a pilot

These come from the category's obligations in the design document. Check each against core/metrics.md (the Kafka vocabulary wins where they differ) and confirm with the user before relying on them.

- `received` per change event; `event.type` = `create`, `update`, `delete`, `read` (snapshot), `truncate`; `event.backfill` = `true` during the snapshot, `false` while streaming.
- Handler runs are timed by the runtime; tag the strand context with the identity and destination tags (`destination.template` = the table, `destination.kind=table`).
- Offset commits by the engine are internal operations (`operation.type=commit`).
- Engine connection state → `event_links_active`.
- Open with the pilot: snapshot progress and phase as a metric (the design document proposes `event_backfill_state`, which is not in the Kafka vocabulary yet).

## Pitfalls

- The engine (Debezium) calls the connector's change consumer on its own threads. Calling `runtime.callMethod` directly there gave only the first event on each thread the observer context: later handler spans had none of the connector's tags and `requests_total` lost `module`, `protocol`, `type`, `destination.template` and `host`. Run each handler and `onError` call on a new virtual thread and wait for it (see "Call the service method from a fresh strand context" in [core/tracing.md](../core/tracing.md)). Do not pass an interrupt of the engine thread on to that virtual thread: Debezium's stop cancels its poll task, and interrupting a virtual thread aborts the handler's socket I/O. Rethrow every throwable from the handler unchanged, checked ones included.
