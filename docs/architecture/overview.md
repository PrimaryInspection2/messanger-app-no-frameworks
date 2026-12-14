# Architecture overview

## System context

Users use Messenger to exchange text messages and return to their chat history. The [scope](../requirements/scope.md) describes the feature stages. The [glossary](../glossary.md) defines terms used in the requirements and design.

## Solution strategy

The backend is a [modular monolith](../adr/0002-start-with-a-modular-monolith.md). It is built and deployed as one application. The [domain ownership boundaries](../adr/0001-domain-ownership-boundaries.md) define who owns account and messaging rules.

## Runtime view

The [direct chat use cases](../requirements/use-cases/direct-chat.md) describe what the sender and recipient can do and what they should see. The first implementation focuses on sending the first message, opening chat history, and replying.
