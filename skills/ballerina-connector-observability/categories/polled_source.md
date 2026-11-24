# polled_source: polled sources

NetSuite, ServiceNow, Zendesk, Jira, GitLab, Salesforce REST, SAP, Dynamics 365, OneDrive, SharePoint, Box, Dropbox, Notion and other modules polling on a timer.

The module pulls from an API on a timer against a cursor or watermark.

## Reference

**Status: pending.** No module in this category has a merged observability implementation, and none is in progress. Follow SKILL.md step 2: stop and ask the user. Build a pilot only when asked; the pilot becomes this category's first reference once it is merged.

## Distribution

Span links: true. One poll returns a batch; the handler span links to the events (2201.14.2).

## Starting points for a pilot

These come from the category's obligations in the design document. Check each against core/metrics.md (the Kafka vocabulary wins where they differ) and confirm with the user before relying on them.

- Each poll the connector makes itself is `event_internal_operation_duration_seconds{operation.type=poll}`.
- `received` per event in the page, not per poll.
- Events dropped by a filter: `received` with `outcome=filtered`.
- Open with the pilot: cursor age (the design document proposes a pending-seconds gauge) and rate-limit headroom.
