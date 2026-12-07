# ADR 0002 — Reading chat history and delivering live updates

**Date:** 2026-12-07 · **Status:** Accepted

## Context

The home page needs a chat list with [latest message previews in Stage 2](../context-and-scope.md#stage-2--channels-and-chat-features). Opening a chat needs its saved history. Live connections stay open while the web app is in use, so they can be a separate scaling and release concern from serving pages.

## Decision

- **Read chat history through the BFF.** The collector owns history and checks access. The BFF adds the profile data needed to display the page.
- **Serve the chat list from the [local BFF projection](0001-boundaries-for-accounts-and-messaging.md).** Keep one latest message preview and activity time per chat. The home page reads the current projection.
- **Keep WebSocket connections in a separate service.** The collector chooses the recipients and publishes projection updates and live notifications independently after saving a message.
- **Confirm delivery when the message is saved and available in history.** This includes the first message in a direct chat. The sender's client can keep the confirmed chat visible while the projection catches up.

See [Messenger interactions](../architecture/initial-interactions.md) for the diagram and technical flows.

## Alternatives considered

| Alternative | Pros | Cons |
| --- | --- | --- |
| **Read history directly from the collector** | Saves one service call. | Exposes a public history API. The browser or collector must supply profiles. |
| **Copy full or recent history to the BFF** | Serves history locally and can isolate some reads from an outage. | Adds writes and storage. Partial copies complicate paging, and all copies still need access checks. |
| **Read the chat list from the collector** | Returns current previews from the primary store and avoids a separate projection. | Adds home page read load to the collector. Sharding by chat may require cross-shard reads or an index by user. |
| **Keep WebSockets in the BFF** | Runs fewer services and can apply list changes before pushing them. | Couples connection scaling and releases to page handling and projection updates. |
| **Confirm the first message after the BFF updates the list** | The new chat is already listed when the confirmation arrives. | A slow projection delays confirmation of a saved message. |
| **Have the realtime service read domain events** | Reuses the event stream. | The realtime service must interpret events and choose recipients. |
| **Have a separate handler create notifications** | Moves notification work out of the collector. | Adds a processing step before live delivery. |
| **Make list reads wait for a chat or projection position** | A caller can request a list that includes a confirmed change. | Reads wait when the projection lags. The caller needs a chat ID or a token. |

## Consequences

- **The home page can show the last known list during a collector outage.** The projection adds events and writes. A reload can briefly show an older preview or omit a new chat while the projection catches up.
- **History reads use the collector.** This keeps one copy of chat history and adds a service call. During a collector outage, users may be unable to open history.
- **Live connections scale and deploy independently of the BFF.** This adds a service and connection routing. A slow projection can affect the list while live notifications continue.
