# ADR 0006 — Derive Delivered and Seen from stored data

**Date:** 2026-12-07 · **Status:** Proposed

The delivery rule was originally recorded in [ADR 0003](0003-reading-chat-history.md).

## Context

The sender needs to know when a message is available in the recipient's chat history and, in a direct chat, how far the recipient has viewed that history. A temporary loss of connection or a closed tab should not lose a pending seen position.

## Decision

### Delivered

The collector has saved the message, and the recipient can read it in chat history. Confirmation can go out after commit, even while the BFF is still updating the chat list.

### Seen

In a direct chat, a message is **Seen** when the recipient's saved seen position covers that message's position in history. The proposed flow uses two HTTP requests to save the position.

1. The recipient's browser sends the chat ID and latest seen position in an HTTP POST to `messenger-bff`.
2. The BFF sends a separate HTTP POST to `message-collector-service`. The collector stores one seen position per participant per chat. It advances the position only when the new position is higher and confirms the saved position through the BFF.
3. When the position advances, the collector publishes `SeenPositionAdvanced` to `realtime.notifications`. In the WebSocket proposal, `live-update-service` forwards it to the sender's browser over WebSocket. The browser shows **Seen** for the sender's messages up to that position.

The recipient's browser keeps the latest unconfirmed position per chat in persistent storage. It retries pending updates after reconnecting or reopening the messenger and clears an update once the collector confirms that position or a newer one.

Both statuses come from the saved message and seen position. Message records have no separate status field for either value.

## Alternatives considered

### Confirming Delivered

| Alternative | Pros | Cons |
| --- | --- | --- |
| **Wait until the new chat appears in the BFF list before confirming Delivered** | The chat is already listed when the sender sees Delivered. | A slow projection delays confirmation even though the message is already in history. |

### Storing and sending Seen

| Alternative | Pros | Cons |
| --- | --- | --- |
| **Store a status on each message** | Reads can return the status directly. | Viewing a page of messages would require updating many message records. |
| **Send seen updates directly from the browser to the collector** | Saves one service call. | Exposes a collector endpoint to the browser. |
| **Queue seen updates through the sender service and Kafka** | The server can accept an update while the collector is temporarily unavailable. | Adds a queue before the collector saves the position. The browser still needs to keep the update until the server accepts it. |
| **Keep pending seen updates only in tab memory** | Simpler browser code. | Closing the tab can lose the latest seen position before the collector saves it. |

## Consequences

The sender can see delivery confirmation before the updated chat appears in a list loaded from the BFF. The browser can keep the confirmed chat visible while the projection catches up. One seen position can cover many messages, and a pending position can be sent when the same browser reconnects.

See [First direct message](../architecture/messaging-interactions.md#first-direct-message) and [Seen in a direct chat](../architecture/messaging-interactions.md#seen-in-a-direct-chat) for the flows.
