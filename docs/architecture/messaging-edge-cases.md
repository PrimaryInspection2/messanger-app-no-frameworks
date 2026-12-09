# Messaging edge cases

This page describes what happens when the [normal messaging flows](messaging-interactions.md#normal-flows) overlap, run late, or lose an update.

## Simultaneous first messages

**Case.** Two users send the first message to each other at the same time.

**Handling.** The collector puts the two account IDs in a fixed order so that sends in either direction use the same pair. Its storage allows only one direct chat for that pair. The transaction that creates the chat also saves its first message and the `DirectChatCreated` outbox record. The collector saves the other message under the same chat ID.

## Chat list projection lag

**Case.** The first message is available in history, but the BFF has yet to add the chat to the list.

**Handling.** Once the sender receives confirmation, the browser keeps the chat ID and display data across a refresh in the same tab, scoped to the signed-in account. It merges entries by chat ID and discards the temporary entry after the BFF returns the chat. A device that missed the notification may briefly omit the chat.

**Alternatives considered.** Reading the send command in the BFF or publishing an early update from the sender service could show the chat sooner, even if sending later fails. A synchronous `initChat` call would make sending depend on the BFF and could leave an empty chat if publishing the command failed. We use the collector's confirmed changes and accept that the list may briefly lag.

## Missed or repeated live updates

**Case.** A browser disconnects or receives a delivery confirmation more than once. Live delivery also degrades if Redis is unavailable.

**Handling in the WebSocket proposal.** During a rollout of `live-update-service`, the affected pods drain connections. Clients reconnect with jittered backoff and catch up from history. They deduplicate delivery confirmations by message ID and use history positions to order messages. History includes the saved seen position when the user reopens the chat. A local BFF copy could also supply that position, but opening the chat already fetches history.

**Open.** How should the system recover if the collector saves a change but stops before publishing its notification? See the [screen recovery draft](messaging-recovery-draft.md#refresh-the-screen-after-reconnecting) for the separate case of a browser reconnecting.

## Unconfirmed sends

**Case.** The sender is waiting for the result of a send.

**Handling.** The client shows a spinner until it has a confirmed result. The sender can send another message while waiting. We considered a separate **Sent** check mark after the command reaches Kafka. Restoring that intermediate result after refresh would need a reliable record.

**Open.** When can the system confirm that it has accepted the send? If the HTTP response is lost, how should the browser check the result and retry? Should a pending send stay visible after refresh? See the [send recovery draft](messaging-recovery-draft.md#recover-a-send-after-losing-the-http-response).

## Pending seen updates

**Case.** The connection drops or the user closes the tab before the browser gets confirmation of a seen position.

**Handling.** The browser keeps the latest unconfirmed position per chat in persistent browser storage, scoped to the signed-in account. The browser retries failed requests while open. On reconnect or when the user next opens the messenger in the same browser, it sends the pending updates for that account. The collector keeps its highest saved position when a repeat or older update arrives. Once the collector confirms that it has saved at least the pending position, the browser clears that update. A higher position reached in the meantime stays pending.
