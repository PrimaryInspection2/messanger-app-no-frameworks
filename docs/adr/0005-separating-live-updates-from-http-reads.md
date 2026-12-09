# ADR 0005 — Separate live updates from HTTP reads

**Date:** 2026-12-07 · **Status:** Proposed

This decision was originally recorded in [ADR 0003](0003-reading-chat-history.md).

## Context

WebSocket connections stay open while the web app is in use. They have different scaling and deployment needs from requests for the chat list and history.

## Decision

The current proposal uses `live-update-service` to handle WebSocket connections. The browser transport is still open. The collector chooses the recipients and publishes addressed notifications after saving a message. The live update service sends the notifications to connected browsers. Publishing notifications and publishing changes for the BFF are independent.

## Alternatives considered

| Alternative | Pros | Cons |
| --- | --- | --- |
| **Keep WebSockets in the BFF** | Runs fewer services and can apply list changes before pushing them. | Couples connection scaling and releases to page handling and projection updates. |
| **Have `live-update-service` read domain events** | Reuses the event stream. | The service must interpret events and choose recipients. |
| **Have a separate handler create notifications** | Moves notification work out of the collector. | Adds a processing step before live delivery. |

## Consequences

Live connections can scale and deploy independently of the BFF. This adds a service and connection routing. Live notifications can continue while the chat list projection catches up.

See [Live updates](../architecture/messaging-interactions.md#live-updates) for the notification path.
