# ADR 0001 — Product Vision and Core Messaging Use Cases

**Date:** 2026-11-30  
**Status:** Proposed

## Context

Messenger App No Framework is a learning project for designing and building a minimal Java messenger.

The product should let users talk privately, participate in a shared conversation, or follow announcements. Each use case has its own rules for who can read, send, or publish messages. See the [Domain Glossary](../domain-glossary.md) for the terms used in this ADR.

## Decision

The proposed product scope covers three core text messaging use cases:

| Use case | User behavior |
| --- | --- |
| Direct chat | Exactly two chat participants exchange private text messages. Both can read and send messages. |
| Group chat | Two or more chat participants share a conversation. Each can read and send messages. |
| Channel | A channel administrator can create a channel. One or more channel publishers can publish messages. Channel subscribers can read those messages. |

Voice and video calls are outside the proposed scope. Image and other file attachments remain optional.

### Account Access and Chat List

Successful registration creates an account and automatically logs the user in. Registration and login both open the home page. It shows the user's direct chats, group chats, and channel subscriptions. After registration, the list is empty. Failed registration or login shows an error. Logging out opens the login page.

Users can open their user profile to view their account information. They can select an existing chat or channel from the chat list to open it.

### Direct Chat

A logged-in user can find another registered user by exact `@username` and send a text message without prior approval from the recipient. The first successful message creates a direct chat for both participants. The chat appears in the recipient's chat list, where they can select it, open it, and reply.

The sender sees a message as sent when the system confirms acceptance. If the system confirms that sending failed, the sender can retry the same message. A recipient who is offline can read accepted messages when they return.

### Group Chat

The creator selects at least one other participant before creating a group chat and can add more participants later. The chat opens for the creator. It appears in each added participant's chat list while their current view stays open.

### Channel

The creator can invite users when creating a channel. Users can select an existing channel from the chat list to open it.

## Consequences

- The three use cases establish the basic participation and publishing rules for later design decisions.
- The group chat administration model is open. Giving the creator the group chat administrator role by default and allowing group chat administrators to grant permissions are proposals.
- Only channel publishers can publish messages. The relationship between the channel administrator and channel publisher roles remains open.

## Alternatives Considered

No alternatives were considered. The three use cases provide a small starting scope for the project.
