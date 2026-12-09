# Messaging interactions

This page describes the normal messaging flows in [Stage 1](../context-and-scope.md#stage-1--basic-messaging). The diagram and live flows show the WebSocket proposal. The browser transport is still open. See [Messaging edge cases](messaging-edge-cases.md) for concurrent sends, delayed updates, and recovery.

## System overview

<img src="../img/messenger-overview.png" width="820" alt="The browser uses HTTP to reach the sender and BFF and the proposed WebSocket connection to receive live updates. The collector publishes chat list events and live notifications to separate Kafka topics.">

[Open the full-size diagram](../img/messenger-overview.png) · [Download the editable tldraw file](../img/messenger-overview.tldr)

The BFF database stores the chat list projection, including the latest previews, and local account profiles. Solid orange arrows show Kafka publishers. Dashed orange arrows point from consumers to their subscribed topics. See [Messaging contracts](messaging-contracts.md) for the names, topics, publishers, and consumers of commands, events, and notifications.

## Normal flows

### First direct message

1. The sender selects an exact `@username` match and opens a preview if the pair has no direct chat. The web client posts the first message to `message-sender-service` and shows a spinner.
2. After preliminary validation, the sender service publishes `SendMessage` to Kafka. A successful HTTP response confirms the handoff. The collector checks the chat rules and finds or creates the direct chat.
3. The collector commits the new chat, message and outbox records together. After commit, its publisher sends `DeliveryConfirmed` to the sender and `DirectChatAvailable` to the recipient through `realtime.notifications`. The live update service forwards them over WebSocket.
4. The sender's client adds the chat to its list and shows **Delivered**. The recipient's client can show the new chat as soon as its notification arrives. Independently, the BFF applies `DirectChatCreated` and `MessageAddedToHistory` from `messaging.events` to add the chat to both lists and update the latest preview.
5. The recipient opens the chat and loads a page of history through the BFF. The recipient can send a reply through the same send flow. The collector saves it in the existing chat.

See [ADR 0006](../adr/0006-confirming-delivery-after-saving.md) for when the system confirms delivery.

### Chat list previews

The home page reads the current chat list projection from `messenger-bff`. The collector publishes `MessageAddedToHistory` to `messaging.events` through its outbox for each saved message. The BFF uses the event to update one latest preview and activity time per chat. It can write updates in batches and keep only the newest update per chat within each batch. It replaces a stored preview only when the incoming history position is newer.

See [ADR 0004](../adr/0004-serving-chat-lists-from-bff-projection.md) for the choice to serve the list from a local projection.

### Reading chat history

When a user opens a chat or loads older messages, the browser sends an HTTP GET to `messenger-bff`. The BFF requests a page from `message-collector-service`. The collector checks that the user is a participant. The BFF uses its local profile data to add display fields such as usernames before returning the page.

See [ADR 0003](../adr/0003-reading-chat-history.md) for the choice to read history through the BFF.

### Live updates

After the collector commits a message and its outbox records, the outbox publisher sends notifications to `realtime.notifications` independently of the updates to `messaging.events`. The collector is the only producer of the notification topic, which is keyed by the account ID of the person receiving the notification.

`live-update-service` authenticates WebSocket connections and uses Redis to find the pods with the recipient's connections. Each browser tab uses one WebSocket for both the home page and the open chat. The client uses the notification to update the preview or add the message to the open chat. Names and avatars come from profile data loaded through the BFF.

See [ADR 0005](../adr/0005-separating-live-updates-from-http-reads.md) for the responsibilities of the live update service and the collector.

### Seen in a direct chat

The recipient's browser sends the chat ID and latest seen position in an HTTP POST to the BFF. The BFF sends a separate HTTP POST to the collector. The collector advances the participant's seen position and confirms the saved position through the BFF.

When the position advances, the collector publishes `SeenPositionAdvanced`. The live update service forwards it to the sender over WebSocket. On reopening the chat, the collector returns the saved seen position with the history.

See [ADR 0006](../adr/0006-confirming-delivery-after-saving.md) for the status rules and [Pending seen updates](messaging-edge-cases.md#pending-seen-updates) for recovery.
