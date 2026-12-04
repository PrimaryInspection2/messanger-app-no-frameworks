# Domain contexts

The messenger is the domain. For [Stage 1](../context-and-scope.md#stage-1--basic-messaging), two bounded contexts define which model owns each rule and piece of data.

## Domain ownership

| Bounded context | Owns | Rules |
| --- | --- | --- |
| Accounts and Access | Account identity, usernames, profile data, and login state. | Registers and authenticates users. Resolves exact `@username` lookups to account IDs. |
| Chats and Messaging | Direct chats, group chats, chat participants, messages, and chat history. | Checks who can read, send messages, or add participants. Keeps one direct chat at most per pair of users. Owns both direct chat creation and the first message that creates it. |

## Context relationship

Chats and Messaging uses account IDs to identify participants. It owns the link between an account and a chat. That link determines which chats appear in the user's list. See the [domain glossary](../domain-glossary.md) for shared terms.

See [ADR 0001](../adr/0001-boundaries-for-accounts-and-messaging.md) for the ownership decision and [Component responsibilities](components.md) for the services and the BFF.
