# Messenger interactions

## System overview

![The browser connects to the sender and BFF over HTTP and to the live update service over WebSocket. The collector publishes chat list events and live notifications to separate Kafka topics.](../img/messenger-overview.png)

Solid orange arrows show Kafka publishers. Dashed orange arrows point from consumers to their subscribed topics. Topic and event names are working names.

## Chat list previews

The home page reads the current chat list projection from `messenger-bff`. For [Stage 2](../context-and-scope.md#stage-2--channels-and-chat-features), the collector publishes `MessageAddedToHistory` to `messaging.events` through its outbox for each saved message. The BFF uses the event to update one latest preview and activity time per chat. It can write updates in batches and keep only the newest update per chat within each batch. It replaces a stored preview only when the incoming history position is newer.

## Reading chat history

When a user opens a chat or loads older messages, the browser sends an HTTP GET to `messenger-bff`. The BFF requests a page from `message-collector-service`. The collector checks that the user is a participant. The BFF uses its local profile data to add display fields such as usernames before returning the page.

## Live updates

The collector commits the message, any new chat and the outbox records together. After commit, the outbox publisher sends addressed notifications to `realtime.notifications` independently of the updates to `messaging.events`. The collector is the only producer of the notification topic, which is keyed by recipient account ID.

`live-update-service` authenticates WebSocket connections and uses Redis to find the pods with the recipient's connections. Each browser tab uses one WebSocket for both the home page and the open chat. The client uses the notification to update the preview or add the message to the open chat. Names and avatars come from profile data loaded through the BFF.

Clients deduplicate repeated delivery confirmations by message ID and use history positions to order messages. A sender can send another message while waiting for confirmation of the first one.

## First direct message

1. The sender selects an exact username match and opens a preview if the pair has no direct chat. The web client posts the first message to `message-sender-service` and shows a spinner.
2. After preliminary validation, the service publishes `SendMessage` to Kafka. A successful response at this point confirms the handoff. The collector checks the chat rules, finds or creates the direct chat for the pair, and saves the message in its history.
3. The collector commits the new chat, message and outbox records together. Its publisher sends the delivery confirmation and the recipient's new-chat notification to `realtime.notifications`. The live update service forwards them over WebSocket.
4. On confirmation, the sender's client adds the chat from the preview to its list and shows Delivered. Independently, the BFF consumes `DirectChatCreated` from `messaging.events` and updates both chat lists.
5. Opening the chat loads a page of history through the BFF. After a reconnect, the client can catch up from history. The recipient can reply in the same direct chat.

**Chat creation alternatives.** Consuming the send command in the BFF, or publishing an early update from the sender service, could show the chat sooner. The send might still fail. A synchronous `initChat` call would also make sending depend on the BFF and could leave an empty chat if publishing the command failed. We use the collector's confirmed changes and accept that the list may briefly lag.

**Seen in a direct chat.** The recipient's client posts the latest viewed position through the BFF to the collector. The collector advances one position per participant in the chat. Retries and older updates leave the furthest position intact. Updating each viewed message would require many writes when a participant views a whole page. The collector publishes `SeenPositionAdvanced` and the live update service forwards the notification to the sender over WebSocket. On reopening, the collector returns the position with history. A local BFF copy could supply the position on its own, but opening the chat already fetches history in the same call.

**Pending send.** We considered a separate Sent check mark after the command reaches Kafka. It would tell the sender that the system had accepted the send, but restoring that intermediate result after refresh would need a reliable record. For now the client shows a spinner until it has a confirmed delivery result.

## Known risk

Until the projection catches up, the sender's client keeps the confirmed chat ID and the display data needed across a refresh in the same tab, scoped to the signed-in account. It merges entries by chat ID and discards the temporary entry after the BFF returns the chat. A device that missed the notification may briefly omit the chat.

If Redis is unavailable, live delivery degrades. During a rollout of `live-update-service`, the affected pods drain connections. Clients reconnect with jittered backoff and catch up from history.

## Open question

Before Delivered, should a pending first send stay visible after refresh? We also need to decide when the system can confirm durable acceptance, how to handle simultaneous first sends and retries, and how to recover a missed update between saving, publishing, and reconnecting.
