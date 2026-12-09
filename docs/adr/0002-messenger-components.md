# ADR 0002 — Define the messenger service structure

**Date:** 2026-12-09 · **Status:** Proposed

## Context

[ADR 0000](0000-architecture-constraints.md) sets the microservice approach. [ADR 0001](0001-domain-ownership-boundaries.md) defines who owns account and chat data. We need to decide how to divide that work into components for [Stage 1](../context-and-scope.md#stage-1--basic-messaging).

## Decision

Use the five components in [Component responsibilities](../architecture/components.md). Keep account data and chat data under separate owners. Separate receiving send requests from applying them to chat history. Serve HTTP reads and handle live browser connections in separate components.

## Alternatives considered

See [ADR 0001](0001-domain-ownership-boundaries.md) for the ownership alternative and [ADR 0005](0005-separating-live-updates-from-http-reads.md) for keeping WebSockets in the BFF.

## Consequences

The sender service can hand off a request before the collector saves the message. HTTP reads and live browser connections can scale and deploy independently. The split adds deployment units and communication between components.

See the [system overview](../architecture/messaging-interactions.md#system-overview) for how the components connect.
