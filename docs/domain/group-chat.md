# Group chat

## Creating a group chat

The user chooses **Create a group chat**, searches for users by username, and selects at least one other participant. A group chat has at least two participants, including the creator. Once the group chat is created, it opens for the creator.

```mermaid
flowchart TD
    create["Create a group chat"] --> search["Search by username"]
    search --> select["Select participants"]
    select --> created["Group chat created"]
    created --> group_opened["Chat opened"]
```

The creator can search for and add more participants after creating the group chat. The group chat appears in the chat list of each added participant, and their current view stays open.

## Opening an existing group chat

The user is logged in and has at least one chat. They select a group chat from the chat list. The chat opens, and the user can write a message.

```mermaid
flowchart TD
    group_list["Chat list"] --> group_selectChat["Select a chat"]
    group_selectChat --> group_opened["Chat opened"]
    group_opened -->|Optional| group_writeMessage["Write a message"]
```
