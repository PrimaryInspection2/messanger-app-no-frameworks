# ADR 0001 — Domain ownership boundaries

**Date:** 2026-12-04 · **Status:** Proposed

## Context

The home page must show a new direct chat for both participants. We considered keeping each user's chat list with their account. We need to decide which context owns chat participation.

## Decision

- **Accounts and Access** owns account identity, usernames, login, and profile data.
- **Chats and Messaging** owns chats, chat participation, messages, and chat history. It enforces the chat rules.

Chats and Messaging uses account IDs from Accounts and Access to identify chat participants.

## Alternatives considered

| Alternative | Pros | Cons |
| --- | --- | --- |
| **Publish chat list updates through Accounts and Access** | One context supplies both account data and chat list updates. | Copies chat participation into Accounts and Access and adds a step to each update. |

## Consequences

Chat creation, membership, and message rules stay together. [ADR 0002](0002-messenger-components.md) explains how these boundaries are implemented.
