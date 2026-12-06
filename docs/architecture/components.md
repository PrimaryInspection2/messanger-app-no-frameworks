# Component responsibilities

The components implement the [domain contexts](domain-contexts.md) and serve the web client.

| Component | Responsibility |
| --- | --- |
| `account-service` | Owns Accounts and Access. Provides account identity and profile data. Publishes changes to account data when other components need them. |
| `message-collector-service` | Owns Chats and Messaging. Applies chat and message rules and publishes chat and message changes. It is the source of the fact that a direct chat was created. |
| `message-sender-service` | Receives send requests, performs preliminary validation, and hands the commands to Chats and Messaging. |
| `messenger-bff` | Serves the home page from a local chat list projection. It uses chat and message updates directly from Chats and Messaging and account data where needed for display. It owns the projection. The original chats, participants, messages, and account data stay with their respective contexts. |

## System overview

TODO: Add a system diagram showing the web client, services, data stores, and how they communicate.

The BFF serves the chat list locally and reads history pages from the collector. It consumes live message events from Kafka and routes them to connected clients over WebSocket. See the [history decision](../adr/0002-reading-chat-history.md).
