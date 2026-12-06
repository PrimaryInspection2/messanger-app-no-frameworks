# Group chat

## Creating a group chat

The user chooses **Create a group chat** and enters a name. A group chat must have a name. Before creating the chat, the creator selects the initial participants. On confirmation, the system creates the group with the creator and the selected users and opens it for the creator.

```mermaid
flowchart TD
    create["Create a group chat"] --> name["Enter group chat name"]
    name --> select["Select initial participants"]
    select --> confirm["Confirm creation"]
    confirm --> created["Group chat created"]
    created --> group_opened["Chat opened"]
```

The creator can [add participants](#adding-a-participant) after creating the group chat. The group chat appears in each new participant's chat list, and their current view stays open.

## Opening an existing group chat

The user is logged in and has at least one chat. They select a group chat from the chat list. The chat opens with its history, and the user can write a message. If there are no messages, the history is empty.

```mermaid
flowchart TD
    group_list["Chat list"] --> group_selectChat["Select a chat"]
    group_selectChat --> group_opened["Chat opened"]
    group_opened -->|Optional| group_writeMessage["Write a message"]
```

## Receiving a message

When a message arrives in a group chat, all chat participants can see it in the chat history. A participant who is offline can read it when they return. Messages appear in chronological order.

```mermaid
flowchart TD
    groupReceived["Message received"] --> groupDisplayed["Message shown in chat"]
```

## Sending a message

- **Validation.** A text message can contain up to 2048 characters and must contain text other than whitespace. The system rejects an empty message, a message containing only whitespace, or a message longer than 2048 characters.
- **Delivered.** The message is available in the group chat history for the other participants. An offline participant can read it after returning.
- **Not delivered.** The sender sees the same result whether validation, sending, or delivery fails. The sender can choose **Retry sending** only after this result is confirmed.
- While the result is unknown, the sender sees no delivery status and cannot retry. If the sender loses their connection to the service, they see the current delivery result when they reconnect, once the service has confirmed it.
- **Idempotency.** A delivered message appears only once in the chat history, even if it is processed more than once or the sender retries it.

```mermaid
flowchart TD
    groupSend["Send message"] --> groupResult{"Delivery result"}
    groupResult -->|Success| groupDelivered["Delivered"]
    groupResult -->|Failure| groupNotDelivered["Not delivered"]
    groupNotDelivered -->|Optional| groupRetry["Retry sending"]
    groupRetry --> groupSend
```

## Adding a participant

In Stage 1, only the group chat creator can add participants. The creator searches by exact `@username`. If no user matches, the system shows **User not found**. If the matched user is already a participant, the system shows a message and keeps the participant list unchanged. Otherwise, the creator can add the user, and they become a participant immediately without having to accept an invitation. The group chat appears in the new participant's chat list. When they open the chat, they can read its full history by default, including messages sent before they joined.

```mermaid
flowchart TD
    groupSearch["Search by username"] -->|Match| groupFound["User found"]
    groupSearch -->|No match| groupNotFound["User not found"]
    groupFound --> groupMembership{"Already a participant?"}
    groupMembership -->|Yes| groupAlreadyAdded["Already a participant"]
    groupMembership -->|No| groupAdd["Add participant"]
    groupAdd --> groupAdded["Participant added"]
    groupAdded --> groupHistory["Chat history available"]
```
