# event_sink: event sinks

WhatsApp, Telegram, Google Chat, Microsoft Teams, Discord, Twilio, Outlook Mail, SMTP, WebSubHub distribution.

The module delivers events outward to a channel or API. Some channels report delivery later (Twilio status callbacks).

## Reference

**Status: pending.** No module in this category has a merged observability implementation, and none is in progress. Follow SKILL.md step 2: stop and ask the user. Build a pilot only when asked; the pilot becomes this category's first reference once it is merged.

## Distribution

Span links: false. Outbound calls are runtime client spans; inject trace context where the channel carries headers.

## Starting points for a pilot

These come from the category's obligations in the design document. Check each against core/metrics.md (the Kafka vocabulary wins where they differ) and confirm with the user before relying on them.

- `published` per event, `success` / `failure`; outbound bytes.
- Tag the runtime client call with the identity and destination tags (`destination.template` = channel or endpoint template, never a phone number or address).
- Delivery receipts, where the channel reports them: `event.stage=confirmed`, `event.outcome` = `delivered`, `read`, `undelivered`, `failed`.
- Open with the pilot: rate-limit headroom.
