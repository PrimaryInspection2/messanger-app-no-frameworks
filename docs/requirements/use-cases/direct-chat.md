# Direct chat

## Business rules

A pair of users can have at most one direct chat. Either user can send more messages in that same chat.

## Starting a direct chat

A logged-in user can choose **Start a chat** from the chat list, whether or not they already have other chats.

```mermaid
flowchart TD
    home["Chat list"] --> start["Start a chat"]
    start --> search["Search by username"]
    search -->|Match| found["User found"]
    search -->|No match| notFound["User not found"]
    found --> existing{"Direct chat exists?"}
    existing -->|Yes| opened["Chat opened"]
    existing -->|No| preview["Open chat preview"]
    preview --> send["Send first message"]
    send -->|Message saved| available["Direct chat available"]
```

Search uses an exact match on `@username`. If no user matches, the system shows **User not found**. If a match is found and a direct chat already exists with that user, it opens with its saved history. Otherwise, the sender can write a message without prior approval from the recipient. The first message saved for the pair creates the direct chat. If both users send at the same time, both messages are saved in that chat.

The preview exists only in the web client. Closing it before sending leaves both chat lists unchanged.

## Receiving the first message

The recipient is logged in and is on the home page. When another user sends them the first message in a direct chat, that chat appears in the chat list. This works whether or not the list already contains other chats.

## Opening an existing direct chat

The user selects a direct chat from the chat list. The chat opens with its saved history, and the user can write a reply.

When the user opens a direct chat for the first time, it opens at the first message. If the user has a seen position and there are newer messages, the chat opens at the last seen message. The user can scroll down to read the newer messages.

## Sending a message

- **Validation.** A text message can contain up to 2048 characters and must contain text other than whitespace. The system rejects an empty message, a message containing only whitespace, or a message longer than 2048 characters.
- **Delivered.** The message is available in the recipient's chat history, in chronological order. An offline recipient can read it after returning.
- **Not delivered.** The sender sees the same result whether validation, sending, or delivery fails. The sender can choose **Retry sending** only after this result is confirmed.
- The sender sees a spinner until the delivery result is confirmed. One check mark shows **Delivered** once the system confirms that the message was saved in the recipient's chat history. After confirmation, the sender can return to the home page or refresh the same tab and still see the chat. After reconnecting, the sender sees the confirmed result when it is available.
- **Idempotency.** A delivered message appears only once in the chat history, even if it is processed more than once or the sender retries it.

## Seen in a direct chat

In Stage 1, the sender sees check marks on each message. One check mark means **Delivered**, and two check marks mean **Seen**.

One seen position records how far the recipient has viewed the chat. The sender's messages through that position count as seen.

A message can advance the recipient's seen position when the direct chat is open in a visible browser tab and the message appears in the visible area of the chat. This applies to messages shown from chat history and messages shown after a real-time update.
