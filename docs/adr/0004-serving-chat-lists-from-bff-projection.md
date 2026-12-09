# ADR 0004 — Serve chat lists from a local BFF projection

**Date:** 2026-12-07 · **Status:** Proposed

This decision was originally recorded in [ADR 0003](0003-reading-chat-history.md).

## Context

The home page needs a chat list with [latest message previews in Stage 1](../context-and-scope.md#stage-1--basic-messaging). Chat membership and message history are owned by the collector.

## Decision

Serve the home page from the local chat list projection in `messenger-bff`. The BFF uses changes published by the collector to update the chat lists and keep one latest message preview and activity time per chat.

## Alternatives considered

| Alternative | Pros | Cons |
| --- | --- | --- |
| **Read the chat list from the collector** | Returns current previews from the primary store and avoids a separate projection. | Adds home page read load to the collector. Sharding by chat may require cross-shard reads or an index by user. |
| **Hold the chat list response until the projection catches up** | The list includes the requested chat or reflects the requested update. | The client sends a chat ID or projection position and waits for the BFF to respond. |

## Consequences

The BFF can show the last known list during a collector outage. The projection adds events and writes. A reload can briefly show an older preview or omit a new chat while the projection catches up.

See [Chat list previews](../architecture/messaging-interactions.md#chat-list-previews) for how the projection is updated.
