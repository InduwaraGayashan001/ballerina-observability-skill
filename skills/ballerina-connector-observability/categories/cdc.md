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
