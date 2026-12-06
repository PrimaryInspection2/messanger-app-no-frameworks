# Messenger interactions

![Message commands, history reads, account updates, and live delivery through the BFF](../img/messenger-overview.png)

The arrows labelled *consumes* identify Kafka subscriptions. The WebSocket arrow shows updates flowing to the web client. Topic and event names are working names.

## First direct message

1. The sender selects an exact username match and opens a preview if the pair has no direct chat. The web client posts the first message to `message-sender-service` and shows a spinner.
2. After preliminary validation, the service publishes `SendMessage` to Kafka. A successful response at this point confirms the handoff. The collector checks the chat rules, finds or creates the direct chat for the pair, and saves the message in its history.
3. The collector publishes `DirectChatCreated` for a new chat and `MessageAddedToHistory` for the saved message. The BFF updates both chat lists. For live delivery, the BFF consumes the event from `messaging.events` and routes its text to the participant's WebSocket connection. This path requires no message-history write in the BFF database. For the first message, the sender sees Delivered once both the history and chat list changes are confirmed.
4. Opening the chat loads a page of history through the BFF. After a reconnect, the client can catch up from history. The recipient can reply in the same direct chat.

**Chat creation alternatives.** Consuming the send command in the BFF, or publishing an early update from the sender service, could show the chat sooner. The send might still fail. A synchronous `initChat` call would also make sending depend on the BFF and could leave an empty chat if publishing the command failed. We use the collector's confirmed changes and accept that the list may briefly lag.

**Seen in a direct chat.** The recipient's client posts the latest viewed position through the BFF to the collector. The collector advances one position per participant in the chat. Retries and older updates leave the furthest position intact. Updating each viewed message would require many writes when a participant views a whole page. The collector publishes `SeenPositionAdvanced` and the BFF forwards it to the sender over WebSocket. On reopening, the collector returns the position with history. A local BFF copy could supply the position on its own, but opening the chat already fetches history in the same call.

**Pending send.** We considered a separate Sent check mark after the command reaches Kafka. It would tell the sender that the system had accepted the send, but restoring that intermediate result after refresh would need a reliable record. For now the client shows a spinner until it has a confirmed delivery result.

## Known risk

`message-collector-service` creates the direct chat and publishes `DirectChatCreated` to Kafka. `messenger-bff` consumes the event and adds the chat to both participants' chat lists. If the sender refreshes the home page before `messenger-bff` applies the event, the list may still omit the new chat.

## Open question

Before Delivered, should a pending first send stay visible after refresh? We also need to decide when the system can confirm durable acceptance, how to handle simultaneous first sends and retries, and how to recover a missed update between saving, publishing, and reconnecting.
