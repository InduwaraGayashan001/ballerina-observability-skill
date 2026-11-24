# push_receiver: push receivers

All `trigger.*` modules, the WebSub subscriber, Google push channels.

You host an endpoint and the source calls you. HTTP server metrics come for free from the http module.

## Reference

**Status: pending.** No module in this category has a merged observability implementation, and none is in progress. Follow SKILL.md step 2: stop and ask the user. Build a pilot only when asked; the pilot becomes this category's first reference once it is merged.

## Distribution

Span links: false. One inbound request is one handler call, parented to the caller through the HTTP headers; no settlement API.

## Starting points for a pilot

These come from the category's obligations in the design document. Check each against core/metrics.md (the Kafka vocabulary wins where they differ) and confirm with the user before relying on them.

- `received` per event, not per request: one webhook POST carrying five events is five increments.
- `received` with `outcome=skipped` and `event.outcome_reason=signature_invalid` when verification fails; `no_handler_matched` when no service method fits.
- If the module owns a subscription (WebSub, Google push channels), renewals and lapses are link transitions; the design document names `event_link_expiry_seconds`, which is not in the Kafka vocabulary yet.
- Open with the pilot: whether the incoming HTTP request span or the dispatched handler span is the event span.
