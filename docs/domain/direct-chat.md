# Direct chat

## Business rules

A pair of users can have at most one direct chat. Either user can send more messages in that same chat.

## Starting a direct chat

The user is logged in and has no chats yet, as happens right after registration. The home page shows an empty chat list and offers **Start a chat**.

```mermaid
flowchart TD
    home["No chats yet"] --> start["Start a chat"]
    start --> search["Search by username"]
    search -->|Match| found["User found"]
    search -->|No match| notFound["User not found"]
    found --> send["Send first message"]
    send -->|Success| created["Direct chat created"]
```

Search uses an exact match on `@username`. If no user matches, the system shows a message that the user was not found. If a match is found, the sender can write a message without prior approval from the recipient. The direct chat is created when the first message is sent successfully.

## Receiving the first message

The recipient is logged in and is on the home page. When another user sends them the first message in a direct chat, that chat appears in the chat list. This works whether or not the list already contains other chats.

```mermaid
flowchart TD
    received["First message received"] --> listed["Direct chat listed"]
    listed --> selectChat["Select a chat"]
    selectChat --> opened["Chat opened"]
```

## Opening an existing direct chat

The user is logged in and has at least one chat. They select a direct chat from the chat list. The chat opens, and the user can write a message.

```mermaid
flowchart TD
    direct_list["Chat list"] --> direct_selectChat["Select a chat"]
    direct_selectChat --> direct_opened["Chat opened"]
    direct_opened -->|Optional| direct_writeMessage["Write a message"]
```

## Sending a message

### Message validation

A text message must contain 1 to 2048 characters. If the message is empty or exceeds 2048 characters, the sender sees a validation error and the message is not sent.

### Send and delivery results

```mermaid
flowchart TD
    send["Send message"] --> valid{"Valid message?"}
    valid -->|No| invalid["Show validation error"]
    valid -->|Yes| result{"Send result"}
    result -->|Accepted| accepted["Message accepted"]
    result -->|Failed| failed["Message not sent"]
    result -->|Unconfirmed| awaiting["Awaiting confirmation"]
    awaiting -->|Result received| result
    failed --> failedNotice["Sender sees an error"]
    failedNotice -->|Optional| retry["Retry sending"]
    retry --> send
    accepted --> sentNotice["Sender sees it as sent"]
    sentNotice --> delivery{"Delivery result"}
    delivery -->|Available| delivered["Sender sees it as delivered"]
    delivery -->|Failed| deliveryError["Show delivery error"]
```

- **Sent.** The system has validated and accepted the message. The sender sees that it was sent.
- **Delivered.** The message is available in the recipient's chat history, even if they are offline. The sender sees that it was delivered. The recipient can read it when they return. The chat history shows messages in chronological order.
- **Sending failed.** If the system confirms that it did not accept a valid message, the sender sees a send error and can retry the same message.
- **Delivery failed.** If the system accepted the message but confirms that it could not make it available to the recipient, the sender sees a delivery error.
- **Awaiting confirmation.** While the send result is unknown, the sender sees neither success nor failure. While the delivery result is unknown, the message still shows as sent. There is no separate progress indicator.
