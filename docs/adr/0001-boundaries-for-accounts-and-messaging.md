# ADR 0001 — Boundaries for accounts and messaging

**Date:** 2026-12-04  
**Status:** Proposed

## Context

The home page must show a new direct chat for both participants. We considered keeping each user's chat list with their account and needed to decide who owns chat participation and how `messenger-bff` learns that a chat was created.

## Decision

- Accounts and Access owns account identity, login, and profile data. Chats and Messaging owns chats, participants, messages, and history.
- `message-collector-service` publishes chat changes, including direct chat creation. `messenger-bff` consumes these events directly and updates its local chat list projection.

## Alternatives considered

- **Publish the chat update through `account-service`.** We first considered an asynchronous request from `message-collector-service` to `account-service` after chat creation. `account-service` would update its copy of the user's chat list and publish an event for `messenger-bff`. We chose to publish the chat change from `message-collector-service` because it already owns the chat and knows both participants. This removes the extra service hop and avoids a second copy of chat membership in `account-service`.
- **Read the list from `message-collector-service` on each home page request.** This would give `messenger-bff` the current list from its owner, with a network call on each read. We chose a local chat list projection. The list can briefly lag behind changes in Chats and Messaging.

## Consequences

Chats and Messaging keeps direct chat creation, membership, and message rules together. `messenger-bff` serves the list from its local chat list projection. For a first direct message, the sender sees Delivered once the message is available in history and the chat is listed for both participants. What a refresh shows before confirmation remains open. See the [interaction sketches](../architecture/initial-interactions.md#open-question) and the separate [history decision](0002-reading-chat-history.md).
