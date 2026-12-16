# Connector categories

Connectors are grouped by **event-flow mechanics: who owns the progress state and who initiates each transfer**. Domain grouping does not work: GitHub and GitLab land in different categories, Salesforce spans three, and Slack is mechanically identical to Shopify.

## Decision tree

Ask the questions in order and stop at the first "yes".

1. **Is the connection itself the unit of work, rather than individual messages?** A long-lived bidirectional stream where you measure connections, frames and close codes.
   → `peer_stream`
2. **Does an embedded capture engine read a database log, with a snapshot phase followed by a streaming phase?**
   → `cdc`
3. **Does the module only send events outward to a channel or API, with no inbound flow?** (A delivery receipt arriving later is still part of this category.)
   → `event_sink`
4. **Does the module host an endpoint that the source calls (webhook, push subscription)?**
   → `push_receiver`
5. **Does the client own a cursor or offset that it can subtract from the end of the log to get lag?**
   → `log_stream`
6. **Does the broker own the delivery state, with explicit per-message settlement (ack, nack, complete, abandon, delete)?**
   → `brokered_queue`
7. **Does the module pull from an API on a timer against a cursor or watermark (updated-since, page token)?**
   → `polled_source`

A module with several clients or listeners can contain more than one category. Classify each one separately and implement each against its own category.

## The seven categories

| Key | Category | Defining trait | Flow | Standard it follows |
|---|---|---|---|---|
| `log_stream` | Streaming log consumer | Client owns a cursor; progress is a subtractable number | Both | OTel messaging.* |
| `brokered_queue` | Brokered messaging client | Broker owns state; explicit per-message settlement | Both | OTel messaging.* + AMQP 1.0 |
| `cdc` | Change-log tailer | Embedded capture engine; snapshot then streaming phase | Ingress | Debezium |
| `push_receiver` | Push receiver | You host an endpoint; the source calls you | Ingress | OTel http.server.* |
| `polled_source` | Polled source | You pull on a timer against a cursor | Ingress | OTel http.client.* |
| `event_sink` | Event sink | You deliver an event outward to a channel or API | Egress | OTel http.client.* |
| `peer_stream` | Persistent peer stream | The connection is the unit, not the message | Both | OTel rpc.* |

## Known connectors

| Category | Connectors |
|---|---|
| `log_stream` | Kafka (`ballerinax/kafka`), Azure Event Hubs, Redis Streams, NATS JetStream, Salesforce Pub/Sub (`salesforce.pubsub`) |
| `brokered_queue` | RabbitMQ (`ballerinax/rabbitmq`), Azure Service Bus (`ballerinax/asb`), Solace (`ballerinax/solace`), ActiveMQ Classic (`ballerinax/activemq.classic`), AWS SQS (`ballerinax/aws.sqs`), Google Pub/Sub, IBM MQ, JMS, ActiveMQ Artemis, Solace JMS, MQTT at QoS 1 or higher |
| `cdc` | MySQL, PostgreSQL, SQL Server and Oracle CDC (`ballerinax/cdc` with the `mysql.cdc.driver`, `postgresql.cdc.driver`, `mssql.cdc.driver`, `oracledb.cdc.driver` drivers) |
| `push_receiver` | All `trigger.*` modules, the WebSub subscriber, Google push channels |
| `polled_source` | Email (`ballerina/email` IMAP and POP3 listener; its SMTP send is covered in the same module), NetSuite, ServiceNow, Zendesk, Jira, GitLab, Salesforce REST, SAP S/4HANA, SAP Business One, Dynamics 365, OneDrive, SharePoint, Box, Dropbox, Notion, Intercom, Mailchimp and any other module pulling on a timer against a cursor |
| `event_sink` | WhatsApp, Telegram, Google Chat, Microsoft Teams, Discord, Twilio, Outlook Mail, WebSubHub distribution to subscribers |
| `peer_stream` | WebSocket, the Salesforce Pub/Sub gRPC transport, the Discord Gateway |

Edge cases:

- **NATS core** (no JetStream) has no cursor and no settlement: classify by the client you are instrumenting. JetStream consumers are `log_stream`.
- **MQTT at QoS 0** has no settlement; it behaves as a `push_receiver`-like subscription with no `settled` stage. Ask the user before treating it as `brokered_queue`.
- **Salesforce Pub/Sub** is `log_stream` for its events (replay id is the cursor) and `peer_stream` for its gRPC connection.

When a connector is not in the table, walk the decision tree, tell the user the result and the question that decided it, and ask them to confirm before implementing. Add the confirmed result to `registry.yaml` (`modules:` list of that category) in the same change.
