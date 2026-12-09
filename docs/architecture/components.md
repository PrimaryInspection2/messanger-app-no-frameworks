# Component responsibilities

These components support the [domain contexts](domain-contexts.md) and serve the web client. [ADR 0002](../adr/0002-messenger-components.md) records the choice to separate these responsibilities.

| Component | Responsibility |
| --- | --- |
| `account-service` | Owns account identity, login, and profile data. Publishes account changes for consumers such as the BFF. |
| `message-sender-service` | Receives send requests, performs preliminary validation, and publishes commands for the collector. |
| `message-collector-service` | Owns chats, participants, and message history. Checks chat access, saves messages, and publishes chat changes and addressed live notifications. |
| `messenger-bff` | Owns the chat list projection and serves the home page from it. Reads history from the collector and adds local profile data for display. |
| `live-update-service` | Sends addressed updates from the collector to connected web clients. In the WebSocket proposal, it authenticates connections and tracks them in Redis. |

## System overview

The [system diagram](messaging-interactions.md#system-overview) shows the web client, services, data stores, and connections. [Messaging interactions](messaging-interactions.md) describes the flows and links to their ADRs.

Online status is planned for [Stage 2](../context-and-scope.md#stage-2--channels-and-chat-features). How to combine connections from several devices and when to mark a user offline after a lost connection are open questions.
