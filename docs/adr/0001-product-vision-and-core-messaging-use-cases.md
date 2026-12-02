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

### Registration and Starting a Direct Chat

1. A user registers, and the system creates their account.
2. The registered user can find another registered user and send them a text message without prior approval from the recipient.
3. When the sender sends the first message, the system creates a direct chat for both participants. The recipient can reply in the same chat.

### User Profile, Chats, and Channels

Users can open their user profile to view their account information, contacts, direct chats, group chats, and channel subscriptions. They can select a contact to start a direct chat or open an existing chat or channel from its list.

## Consequences

- The three use cases establish the basic participation and publishing rules for later design decisions.
- The group chat administration model is open. Giving the creator the group chat administrator role by default and allowing group chat administrators to grant permissions are proposals.
- Only channel publishers can publish messages. The relationship between the channel administrator and channel publisher roles remains open.

## Alternatives Considered

No alternatives were considered. The three use cases provide a small starting scope for the project.
