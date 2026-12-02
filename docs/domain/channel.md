# Channel

A channel is a space for publishing announcements. Channel publishers can publish messages, and channel subscribers can read them.

## Creating a channel

The user chooses **Create a channel**. They can invite other users during creation or skip this step.

```mermaid
flowchart TD
    createChannel["Create a channel"] -->|Invite users| inviteUsers["Invite users"]
    createChannel -->|Skip invitations| channelCreated["Channel created"]
    inviteUsers --> channelCreated
```

## Opening an existing channel

The user selects a channel from the chat list. The channel opens.

```mermaid
flowchart TD
    channelList["Chat list"] --> selectChannel["Select a channel"]
    selectChannel --> channelOpened["Channel opened"]
```
