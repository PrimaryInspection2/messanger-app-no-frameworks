# ADR 0001 — Domain ownership boundaries

**Date** 2026-12-11 · **Status** Accepted

## Context

The home page must show a new direct chat for both participants. We considered keeping each user's chat list with their account. We need to decide which context owns chat participation.

## Decision

- **Accounts and Access** owns account identity, usernames, login, and profile data.
- **Chats and Messaging** owns chats, chat participation, messages, and chat history. It enforces the chat rules.

Chats and Messaging uses account IDs from Accounts and Access to identify chat participants.

## Alternatives considered

### Publish chat list updates through Accounts and Access

- **Pros** — One context supplies both account data and chat list updates.
- **Cons** — Accounts and Access needs a copy of chat participation and a way to keep it current.
- **Why we passed** — Chat lists use the same participation rules as reading and sending messages. Keeping ownership in Chats and Messaging gives those rules one owner and avoids synchronizing participation data for the account context.

## Consequences

Chat creation, membership, and message rules stay together. These ownership boundaries guide how we organize the code in the [modular monolith](0002-start-with-a-modular-monolith.md).
