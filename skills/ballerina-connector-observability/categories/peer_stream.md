# peer_stream: persistent peer streams

WebSocket, the Salesforce Pub/Sub gRPC transport, the Discord Gateway.

The connection is the unit of work: you measure connections, their duration, frames and bytes per direction, and close codes.

## Reference

**Status: pending.** No module in this category has a merged observability implementation, and none is in progress. Follow SKILL.md step 2: stop and ask the user. Build a pilot only when asked; the pilot becomes this category's first reference once it is merged.

## Distribution

Span links: unknown. Decide with the pilot.

## Starting points for a pilot

These come from the category's obligations in the design document. Check each against core/metrics.md (the Kafka vocabulary wins where they differ) and confirm with the user before relying on them.

- `event_links_active` and link transitions are the primary signals.
- Bytes per direction through `event_bytes_transferred_total`.
- Open with the pilot: connection duration and close-code distribution, which have no metric in the Kafka vocabulary yet.
