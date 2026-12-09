# Domain Glossary

Use these terms in project discussions, requirements, ADRs, diagrams, and code that expresses domain concepts. Add recurring terms once their meaning is agreed.

## Conversations

| Term | Definition |
| --- | --- |
| Chat | A conversation in which participants can exchange messages. A chat is either a direct chat or a group chat. |
| Chat list | The list on the home page where users can see and select their chats and channel subscriptions. |
| Chat list projection | The local read model used by `messenger-bff` to show a user's chat list. It is built from chat and message updates and the account data needed for display. |
| Direct chat | A private chat between exactly two participants. Each pair can have at most one direct chat. Both can read and send messages. |
| Group chat | A named chat with one or more participants. Participants can read and send messages. |
| Channel | A space for publishing announcements. Channel publishers can publish messages. Channel subscribers can read them. |
| Chat participant | A user who takes part in a direct chat or group chat. |
| Group chat creator | The user who creates a group chat and is one of its participants. |
| Group chat administrator | A participant appointed by the group chat creator who can add participants to that group chat. |
| Channel administrator | A user who can create and administer a channel. The relationship between administrator and publisher permissions is open. |
| Channel publisher | A user with permission to publish messages in a channel. |
| Channel subscriber | A user who subscribes to a channel and can read its messages. Publishing requires separate permission. |

## Users and Access

| Term | Definition |
| --- | --- |
| User | A person with a registered account in the messenger. |
| Account | The identity the system creates when a person registers. |
| Home page | The page that opens after registration or login and shows the user's chat list. |
| User profile | The view where a user can see their account information, chats, and channel subscriptions. |
| Username | The name that can be used to find a user, written as `@username`. |
| Registration | The process by which a person creates an account in the messenger. |
| Authentication | Establishing the identity of a user. |
| Authorization | Checking whether a user is allowed to perform an action. |

## Messaging

| Term | Definition |
| --- | --- |
| Message | An item sent in a chat or published in a channel. |
| Sender | A user who sends a message, including the first message that starts a direct chat. |
| Recipient | A user to whom a message is sent. |
| Accepted message | A message the system has taken responsibility for preserving and delivering. |
| Message delivery | Making a message available to the recipient in the chat. |
| Delivered | The message has been saved in the recipient's chat history and is available to read. |
| Seen position | The latest position in a chat that a participant has confirmed viewing. |
| Seen | In a direct chat, the recipient's seen position covers the message. |
| Not delivered | The delivery status shown after a confirmed failure during validation, sending, or delivery. |
| Retry sending | The action that lets the sender try sending the same message again after a confirmed Not delivered result. |
| Idempotency | A delivered message appears once in chat history, even if it is processed or retried more than once. |
| Chat history | The messages in a chat that its participants can view when they open or return to it. |
| Start a direct chat | Send the first message to a user. The system creates the direct chat for both participants. |

## Commands, events, and notifications

Use these names in documentation and diagrams. See [Messaging contracts](architecture/messaging-contracts.md) for topics, publishers, and consumers.

| Term | Definition |
| --- | --- |
| `SendMessage` | A command to send a text message in a chat or start a direct chat. |
| `AccountRegistered` | A domain event that a new account was created. |
| `AccountProfileUpdated` | A domain event that an account's profile data changed. |
| `DirectChatCreated` | A domain event that a new direct chat was created. |
| `MessageAddedToHistory` | A domain event that a message was saved in a chat's history. |
| `DirectChatAvailable` | A live notification that a newly created direct chat is available to the recipient. |
| `MessageAvailable` | A live notification that a new message is available in an existing chat. |
| `DeliveryConfirmed` | A live notification that a sent message is available in the recipient's chat history. |
| `SeenPositionAdvanced` | A live notification that a participant's saved seen position in a direct chat moved forward. |
