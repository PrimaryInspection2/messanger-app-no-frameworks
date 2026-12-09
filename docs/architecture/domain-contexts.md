# Domain contexts

Two bounded contexts own the domain data and rules for [Stage 1](../context-and-scope.md#stage-1--basic-messaging).

| Bounded context | Owns |
| --- | --- |
| Accounts and Access | Account identity, usernames, profile data, and login state. |
| Chats and Messaging | Direct chats, group chats, chat participation, messages, and chat history. |

## Context relationship

Accounts and Access resolves usernames to account IDs. Chats and Messaging uses those IDs to identify participants. Chat participation determines which chats appear in a user's chat list. Chats and Messaging checks who can read or send messages and who can add participants. It owns direct chat creation and enforces the rule that a pair of accounts can have at most one direct chat.

See [ADR 0001](../adr/0001-domain-ownership-boundaries.md) for the proposed ownership boundaries and [Component responsibilities](components.md) for the services that support these contexts. The [domain glossary](../domain-glossary.md) defines shared terms.
