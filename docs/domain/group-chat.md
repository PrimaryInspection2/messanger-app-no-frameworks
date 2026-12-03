# Group chat

## Creating a group chat

The user chooses **Create a group chat**. The creator is initially the only participant. The group chat opens for the creator.

```mermaid
flowchart TD
    create["Create a group chat"] --> created["Group chat created"]
    created --> group_opened["Chat opened"]
    group_opened -->|Optional| group_invite["Invite users"]
```

The creator can search by username and invite other users after creating the group chat. The group chat appears in the chat list of each added participant, and their current view stays open.

## Opening an existing group chat

The user is logged in and has at least one chat. They select a group chat from the chat list. The chat opens, and the user can write a message.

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

```mermaid
flowchart TD
    groupSend["Send message"] --> groupResult{"Send result"}
    groupResult -->|Accepted| groupAccepted["Message accepted"]
    groupResult -->|Failed| groupFailed["Message not sent"]
    groupResult -->|Unconfirmed| groupAwaiting["Awaiting confirmation"]
    groupAwaiting -->|Result received| groupResult
    groupAccepted --> groupSentNotice["Sender sees it as sent"]
    groupFailed --> groupFailedNotice["Sender sees an error"]
    groupFailedNotice -->|Optional| groupRetry["Retry sending"]
    groupRetry --> groupSend
```

- **Accepted.** Once the system confirms acceptance, the sender sees the message as sent. It becomes available to the other chat participants. Those who are offline can read it when they return.
- **Failed.** When the system confirms the message was not accepted, the sender sees that it was not sent and can retry the same message.
- **Awaiting confirmation.** Until the outcome is known, the system shows neither success nor failure. There is no separate progress indicator.

## Adding a participant

In Stage 1, only the group chat creator can add participants. The creator finds the user by exact `@username` and adds them to the chat. If the user is already a participant, the system shows a message and keeps the participant list unchanged. The group chat appears in the new participant's chat list. When they open the chat, they can read its full history by default, including messages sent before they joined.

```mermaid
flowchart TD
    groupSearch["Search by username"] -->|Match| groupFound["User found"]
    groupFound --> groupMembership{"Already a participant?"}
    groupMembership -->|Yes| groupAlreadyAdded["Already a participant"]
    groupMembership -->|No| groupAdd["Add participant"]
    groupAdd --> groupAdded["Participant added"]
    groupAdded --> groupHistory["Chat history available"]
```
