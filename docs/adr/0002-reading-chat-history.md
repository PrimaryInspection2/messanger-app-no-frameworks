# ADR 0002 — Reading chat history

**Date:** 2026-12-06
**Status:** Proposed

## Context

We first expected the BFF to keep every message it received and serve history locally. That would mean storing and writing every message twice at the application level. Each database could also have its own replicas. With the same encoding and replication settings, a second full history would roughly double the storage for message data. The actual bill depends on retention, indexes, replicas and hosting prices. We cannot estimate it reliably yet. We have an estimate for incoming messages, but we have yet to measure how often users load history.

## Decision

Start by reading chat history from its owner, `message-collector-service`. On opening a chat or loading older messages, `messenger-bff` requests a page of history from it. In an open chat, the BFF can forward the message text from a messaging event over WebSocket. Live delivery needs no extra history read. The home page still uses the [local chat list projection](0001-boundaries-for-accounts-and-messaging.md).

## Alternatives considered

- **Keep full history in the BFF.** History reads could scale independently. During a collector outage the BFF could serve the history it already has if it can still check access. Every message would need a second write and storage. The copy can lag, miss updates, and need rebuilding. Waiting for the second write before pushing a message also adds delivery time.
- **Keep recent history in the BFF.** We considered keeping a month locally and reading older pages from the collector. This saves calls for recent pages and limits storage. The BFF still writes every incoming message and must know whether a cached page is complete. A page can contain messages while its latest update is missing.

## Consequences

Reading from the collector avoids maintaining a second history. Each history request adds a service call. Read handlers and command workers can scale separately. If both use the same database node, they still compete for its capacity. Read replicas can move history reads off the write node, at the cost of storage and possible lag. If the collector is unavailable, the user may temporarily be unable to open history. Revisit this choice if history must stay readable during that outage or measurements show that history reads limit capacity. See the [quality requirements](../quality-requirements.md).
