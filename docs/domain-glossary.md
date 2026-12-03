# Domain Glossary

Use these terms in requirements, ADRs, diagrams, and code that expresses domain concepts. When a new entity, role, or workflow is agreed, add its definition here and use the same term in the related documents.

## Conversations

| Term | Definition |
| --- | --- |
| Chat | A conversation in which participants can exchange messages. A chat is either a direct chat or a group chat. |
| Chat list | The list on the home page where users can see and select their chats and channel subscriptions. |
| Direct chat | A private chat between exactly two participants. Each pair can have at most one direct chat. Both can read and send messages. |
| Group chat | A chat with one or more participants. Participants can read and send messages. |
| Channel | A space for publishing announcements. Channel publishers can publish messages. Channel subscribers can read them. |
| Chat participant | A user who takes part in a direct chat or group chat. |
| Group chat administrator | A participant appointed by the group chat creator who can add participants to that group chat. |
| Channel administrator | A user who can create and administer a channel. The relationship between administrator and publisher permissions is open. |
| Channel publisher | A user with permission to publish messages in a channel. |
| Channel subscriber | A user who subscribes to a channel and can read its messages. Publishing requires separate permission. |

## Users and Access

| Term | Definition |
| --- | --- |
| User | A person with a registered account in the messenger. |
| Account | The identity the system creates when a person registers. |
| User profile | The view where a user can see their account information, chats, and channel subscriptions. |
| Username | The name that can be used to find a user, written as `@username`. |
| Registration | The process by which a person creates an account in the messenger. |
| Authentication | Establishing the identity of a user. |
| Authorization | Checking whether a user is allowed to perform an action. |

## Messaging

| Term | Definition |
| --- | --- |
| Message | An item sent in a chat or published in a channel. |
| Sender | The chat participant who sends a message. |
| Recipient | The chat participant to whom a message is sent. |
| Accepted message | A message the system has taken responsibility for preserving and delivering. The sender sees it as sent after the system confirms acceptance. |
| Message delivery | Making a message available to the recipient in the chat. |
| Chat history | The messages in a chat that its participants can view when they open or return to it. |
| Start a direct chat | Send the first message to a user. The system creates the direct chat for both participants. |
