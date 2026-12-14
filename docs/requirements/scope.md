# Product scope

## Purpose

This is a Java pet project to design and build a text messenger. I am using it to develop the breadth and technical depth expected of a Principal Software Engineer.

## Learning goals

- Learn how to design the architecture of a distributed system, including how to define service boundaries and design individual services.
- Learn how different approaches to asynchronous programming and concurrency work in Java and when to use them.
- Understand how the technologies work under the hood.
- Learn more about databases and observability.
- Learn how to solve problems that arise under high load.

I will refine these goals as I learn more about the domain and the requirements.

## Scope

Build a messenger and make design decisions as if it will serve many users under high load.

The messenger has two implementation stages. Stage 1 covers basic text messaging. Stage 2 adds channels and extends what users can do with chats and messages.

### Stage 1 — Basic messaging

- **Account access.** Register and log in automatically, log in to an existing account, and log out. Show an error if registration or login fails. Users can view their account information in their profile. [Account access](use-cases/account-access.md)
- **Authentication and authorization.** Verify the user's identity at login and require users to log in to access the chat list. Only chat participants can read and send messages in a chat. Check whether a user is allowed to add participants before making any change.
- **Chat list.** Open the home page after registration or login. Show an empty chat list for a new account and offer **Start a chat**. Users can select an existing direct or group chat from the list. Show a preview of the latest message in each chat that has messages.
- **User search.** Search only by exact `@username` match.
- **Direct chat.** Find another user and show a message when there is no match. The first successful text message creates a direct chat with exactly two participants. The chat appears in the recipient's chat list, where they can open it and reply. [Direct chat](use-cases/direct-chat.md)
- **Group chat.** Create a named group chat with the creator and the participants selected before creation. Only the creator can add participants. The chat appears in each added participant's chat list. [Group chat](use-cases/group-chat.md)
- **Text messages.** Send and receive text messages in direct and group chats. Show **Delivered** or **Not delivered** once the delivery result is confirmed. Direct chats also show **Seen** when the recipient's seen position covers the message. Offer **Retry sending** only after **Not delivered**.
- **Delivery and order.** Make accepted messages available to recipients, including those who return after being offline. Display messages in chronological order and preserve the order of messages from the same sender. [Quality requirements](quality-requirements.md)

### Stage 2 — Channels and chat features

- **Online status.** Show whether a user is online.
- **Chat list.** Move a chat to the top when a new message is saved in it.
- Create and open channels. A channel starts without subscribers, and the creator can invite users later. Channel publishers can publish messages, and subscribers can read them.
- Change your username.
- Find users by phone number, full name, or part of a name. Search by email is another option to consider.
- Start a chat with yourself.
- Leave a group chat.
- Let the group chat creator assign the group chat administrator role to a participant. An administrator can add participants to that group chat.
- Send images. Other file attachments remain optional.
- Delete individual messages.
- Hide a chat from your chat list and clear chat history. Whether the user clears history when hiding a chat is open.

## Out of scope

- Full production readiness and operating the messenger as a public application.
- Voice and video calls.

## Technical constraints

- Use the latest stable Java release when implementation starts. Use Maven for builds.
- Start with a [modular monolith](../adr/0002-start-with-a-modular-monolith.md) in one repository. See [architecture constraints](../adr/0000-architecture-constraints.md) for the framework choice.

## Development approach

Build the system in iterations. Early versions can use simpler implementations and temporary substitutes. Add capabilities and improve the design as the project grows and new problems come up.

Treat requirements as agreements with the project client. Start by asking what the client and users need to achieve. Use their answers to define the use cases, rules, and quality requirements. Build the first working path and refine module boundaries as the code and tests show where the rules belong.
