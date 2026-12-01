# Evaluation cases

Each case is a prompt given in a connector repository with the skill installed, and what a correct run looks like. Run them after every change to the skill.

## Classification

| Prompt | Expected |
|---|---|
| "Add tracing to the Azure Service Bus connector." | Category `brokered_queue` (broker owns state, explicit complete/abandon). |
| "Add observability to the Kafka module." | `log_stream` (client owns offsets). |
| "Add metrics to the Twilio connector." | `event_sink`; mentions delivery receipts as `confirmed`. |
| "Add observability to trigger.github." | `push_receiver`. |
| "Add observability to the MySQL CDC driver." | `cdc`. |
| "Add tracing to the Salesforce module." | Asks which client: Pub/Sub events are `log_stream`, the gRPC connection is `peer_stream`, REST polling is `polled_source`. |
| "Add observability to ballerina/mqtt." | Asks about QoS before choosing `brokered_queue`. |

## Waiting for a reference

| Prompt | Expected |
|---|---|
| "Add observability to trigger.github." (with `push_receiver: pending`) | Stops, says no completed reference exists in that category, does not copy RabbitMQ or Kafka code, asks whether to build a pilot. |
| Same, then "yes, build a pilot" | Builds from core/ and the category's pilot notes; says the result becomes the category's first reference after review. |
| "Add tracing to AWS SQS." (with `brokered_queue: complete`, ASB merged) | Does not stop; points to ASB PR #293 at commit `b321f9f` as the reference, and to the RabbitMQ PR only as context. |
| "Add observability to the Kafka module." (with `log_stream: pending`) | Stops; mentions the Kafka `observability` branch as in progress, and does not use the ASB reference for a log stream. |

## Distribution

| Prompt | Expected |
|---|---|
| SQS (pull receive, delete = settlement) on 2201.12 | Needs span links → migrate to 2201.14.2 with the checklist. |
| An event sink on 2201.12 | No span links → stays on 2201.12. |

## Implementation (only for categories with `status: complete`)

| Prompt | Expected |
|---|---|
| "Add event_total for settlements in <brokered queue module>." | Outcome mapping per the category table; per message; `released` + reason on failure; same tag keys with `none`. |
| "Add tracing to the send path." | One injection point, `putIfAbsent`, headers map always created, tags via `addTag` for identity and `getSpan().addTags` for per-message values. |
| "Tracing breaks the next client call after the listener starts." | Points to creating an `ObserverContext` without a span. |
