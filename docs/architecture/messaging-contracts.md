# Messaging contracts

Use these names in the documentation and diagrams. The [glossary](../domain-glossary.md#commands-events-and-notifications) defines what each message means.

| Kind | Name | Kafka topic | Publisher | Consumer and destination |
| --- | --- | --- | --- | --- |
| Command | `SendMessage` | `messaging.commands` | `message-sender-service` | `message-collector-service` |
| Domain event | `AccountRegistered` | `accounts.events` | `account-service` | `messenger-bff` |
| Domain event | `AccountProfileUpdated` | `accounts.events` | `account-service` | `messenger-bff` |
| Domain event | `DirectChatCreated` | `messaging.events` | `message-collector-service` | `messenger-bff` |
| Domain event | `MessageAddedToHistory` | `messaging.events` | `message-collector-service` | `messenger-bff` |
| Live notification | `DirectChatAvailable` | `realtime.notifications` | `message-collector-service` | `live-update-service` forwards it to the recipient. |
| Live notification | `MessageAvailable` | `realtime.notifications` | `message-collector-service` | `live-update-service` forwards it to the recipient. |
| Live notification | `DeliveryConfirmed` | `realtime.notifications` | `message-collector-service` | `live-update-service` forwards it to the sender. |
| Live notification | `SeenPositionAdvanced` | `realtime.notifications` | `message-collector-service` | `live-update-service` forwards it to the other participant in the direct chat. |

In the current proposal, the browser reports a seen position through an HTTP request to the BFF. `SeenPositionAdvanced` is the notification the collector publishes after the saved position advances. The transport for live notifications from the service to the browser is still open.

See the [system overview](messaging-interactions.md#system-overview) and [normal flows](messaging-interactions.md#normal-flows) for how the components interact.
