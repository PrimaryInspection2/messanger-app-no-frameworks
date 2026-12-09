# ADR 0003 — Read chat history through the BFF

**Date:** 2026-12-07 · **Status:** Proposed

## Context

When a user opens a chat, the web client needs saved messages and profile data for display.

## Decision

The web client requests chat history from `messenger-bff`. The BFF requests a page from the collector, which owns the history and checks that the user is a participant. The BFF adds the profile data needed to display the page.

## Alternatives considered

| Alternative | Pros | Cons |
| --- | --- | --- |
| **Read history directly from the collector** | Saves one service call. | Exposes a public history API. The browser or collector must supply profiles. |
| **Copy full or recent history to the BFF** | Serves history locally and can isolate some reads from an outage. | Adds writes and storage. Partial copies complicate paging, and all copies still need access checks. |

## Consequences

The design keeps one copy of chat history and adds a service call to each history read. If the collector is unavailable, users may be unable to open history.

See [Reading chat history](../architecture/messaging-interactions.md#reading-chat-history) for the request path.
