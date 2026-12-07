# ADR 0001 — Boundaries for accounts and messaging

**Date:** 2026-12-04 · **Status:** Proposed

## Context

The home page must show a new direct chat for both participants. We considered keeping each user's chat list with their account and needed to decide who owns chat participation and how `messenger-bff` learns that a chat was created.

## Decision

- **Keep chat ownership in `message-collector-service`.** Chats and Messaging owns chats, participants, messages, and history. Accounts and Access owns account identity, login, and profile data.
- **Serve the chat list from a local projection in `messenger-bff`.** After creating a direct chat, the collector publishes the change. The BFF uses it to update the list for both participants.

## Alternatives considered

| Alternative | Pros | Cons |
| --- | --- | --- |
| **Publish chat list updates through `account-service`** | One service supplies the chat list and account data to the BFF. | Copies chat membership into the account service and adds a service hop to each update. |
| **Read the chat list from the collector on each home page request** | The BFF reads current membership from its owner. | Every home page request needs a call to the collector. |

## Consequences

- **The BFF can serve the list locally.** A newly created chat may briefly be missing while the projection catches up.
- **Direct chat creation, membership, and message rules stay together.** Delivery confirmation follows the [history and live updates decision](0002-reading-chat-history.md). See the [first direct message flow](../architecture/initial-interactions.md#first-direct-message).
