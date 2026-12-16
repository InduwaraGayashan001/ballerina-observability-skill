# event_sink: event sinks

WhatsApp, Telegram, Google Chat, Microsoft Teams, Discord, Twilio, Outlook Mail, WebSubHub distribution. (Email's SMTP send is covered with the email module, which is a polled_source.)

The module delivers events outward to a channel or API. Some channels report delivery later (Twilio status callbacks).

## Reference

**Status: pending.** Twilio (`ballerinax/twilio`) has merged metrics, PR ballerina-platform/module-ballerinax-twilio#259, at commit [`65f9b07`](https://github.com/ballerina-platform/module-ballerinax-twilio/tree/65f9b070dd0fef5bd848c71c13995f45471d2de3), on 2201.14.2. It is written in Ballerina (`ballerina/observability.bal`, with `ballerina/observe`), not in native Java, so the procedure in SKILL.md does not cover it yet. Follow SKILL.md step 2: stop and ask the user. If they ask for a pilot, use Twilio as the guide for this category:

- Only calls that send an event count (`createMessage`, `createCall`, ...); list, fetch, update and delete publish nothing.
- `event_total{event.stage=published}` with `success` / `failure` (transport errors, non-2xx and binding failures are failures); `event_bytes_transferred_total{direction=outbound}` from the request body, on success.
- `destination.template` is the templated API resource and `destination.kind=endpoint`; no account id, token, phone number or body in any tag.
- Identity tags on the runtime's own metrics and span (`observe:addTagToMetrics`, `addTagToSpan`); `event.id` and `event.size` on the span only.
- Every call wrapped in `trap`; nothing runs unless metrics or tracing are enabled.
- Delivery receipts arrive by status callback, so `confirmed` belongs to the trigger module, not here.

## Distribution

Span links: false. Outbound calls are runtime client spans; inject trace context where the channel carries headers.

## Starting points for a pilot

These come from the category's obligations in the design document. Check each against core/metrics.md (the Kafka vocabulary wins where they differ) and confirm with the user before relying on them.

- `published` per event, `success` / `failure`; outbound bytes.
- Tag the runtime client call with the identity and destination tags (`destination.template` = channel or endpoint template, never a phone number or address).
- Delivery receipts, where the channel reports them: `event.stage=confirmed`, `event.outcome` = `delivered`, `read`, `undelivered`, `failed`.
- Open with the pilot: rate-limit headroom.
