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
    send -->|Success| created["Direct chat created"]
```

Search uses an exact match on `@username`. If no user matches, the system shows **User not found**. If a match is found and a direct chat already exists with that user, it opens with its saved history. Otherwise, the sender can write a message without prior approval from the recipient. The direct chat is created when the first message is sent successfully.

Closing the preview before sending leaves both chat lists unchanged.

## Receiving the first message

The recipient is logged in and is on the home page. When another user sends them the first message in a direct chat, that chat appears in the chat list. This works whether or not the list already contains other chats.

```mermaid
flowchart TD
    received["First message received"] --> listed["Direct chat listed"]
    listed --> selectChat["Select a chat"]
    selectChat --> opened["Chat opened"]
```

## Opening an existing direct chat

The user is logged in and has at least one chat. They select a direct chat from the chat list. The chat opens with its history, and the user can write a message. If there are no messages, the history is empty.

```mermaid
flowchart TD
    direct_list["Chat list"] --> direct_selectChat["Select a chat"]
    direct_selectChat --> direct_opened["Chat opened"]
    direct_opened -->|Optional| direct_writeMessage["Write a message"]
```

## Sending a message

- **Validation.** A text message can contain up to 2048 characters and must contain text other than whitespace. The system rejects an empty message, a message containing only whitespace, or a message longer than 2048 characters.
- **Delivered.** The message is available in the recipient's chat history, in chronological order. An offline recipient can read it after returning.
- **Not delivered.** The sender sees the same result whether validation, sending, or delivery fails. The sender can choose **Retry sending** only after this result is confirmed.
- The sender sees the outgoing message with a spinner while waiting for confirmation. One check mark shows **Delivered**. For the first message, it appears once the message is available in history and the chat is listed for both participants. After reconnecting, the sender sees the confirmed result when it is available.
- **Idempotency.** A delivered message appears only once in the chat history, even if it is processed more than once or the sender retries it.

```mermaid
flowchart TD
    directSend["Send message"] --> directResult{"Delivery result"}
    directResult -->|Success| directDelivered["Delivered"]
    directResult -->|Failure| directNotDelivered["Not delivered"]
    directNotDelivered -->|Optional| directRetry["Retry sending"]
    directRetry --> directSend
```

## Seen in a direct chat

In Stage 1, two check marks mean **Seen**. One seen position records how far the recipient has viewed the chat. The sender's messages through that position count as seen. The exact action that advances the position is open.
