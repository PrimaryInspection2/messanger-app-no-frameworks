# Direct chat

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

Search uses an exact match on `@username`. If no user matches, the system shows a message that the user was not found. If a match is found, the sender can write a message. The direct chat is created when the first message is sent successfully.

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

```mermaid
flowchart TD
    send["Send message"] --> result{"Send result"}
    result -->|Accepted| accepted["Message accepted"]
    result -->|Failed| failed["Message not sent"]
    result -->|Unconfirmed| awaiting["Awaiting confirmation"]
    awaiting -->|Result received| result
    accepted --> sentNotice["Sender sees it as sent"]
    failed --> failedNotice["Sender sees an error"]
    failedNotice -->|Optional| retry["Retry sending"]
    retry --> send
```

- **Accepted.** Once the system confirms acceptance, the sender sees the message as sent. The recipient sees the message in chronological order in the chat history. If the recipient is offline, they can read it when they return.
- **Failed.** When the system confirms the message was not accepted, the sender sees that it was not sent and can retry the same message.
- **Awaiting confirmation.** Until the outcome is known, the system shows neither success nor failure. There is no separate progress indicator.
