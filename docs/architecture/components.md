# Component responsibilities

The components implement the [domain contexts](domain-contexts.md) and serve the web client.

| Component | Responsibility |
| --- | --- |
| `account-service` | Owns Accounts and Access. Provides account identity and profile data. Publishes changes to account data when other components need them. |
| `message-collector-service` | Owns Chats and Messaging. Applies chat and message rules and publishes chat and message changes. It is the source of the fact that a direct chat was created. |
| `message-sender-service` | Receives send requests, performs preliminary validation, and hands the commands to Chats and Messaging. |
| `messenger-bff` | Serves the home page from a local chat list projection. It uses chat and message updates directly from Chats and Messaging and account data where needed for display. It owns the projection. The original chats, participants, messages, and account data stay with their respective contexts. |

See [Initial interaction sketches](initial-interactions.md) for the first two flows and the open question about chat list freshness.
