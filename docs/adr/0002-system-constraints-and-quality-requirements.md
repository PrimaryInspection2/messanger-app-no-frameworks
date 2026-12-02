# ADR 0002 — System Constraints and Quality Requirements

**Date:** 2026-11-30  
**Status:** Proposed

## Context

[ADR 0001](0001-product-vision-and-core-messaging-use-cases.md) describes the product vision and core messaging use cases. This ADR records system-wide constraints and quality requirements. The direct chat is the reference scenario for the workload assumptions and quality targets discussed here. See the [Domain Glossary](../domain-glossary.md) for the terms used in this ADR. The project is educational and uses a high-load scenario to exercise architectural decisions about scale and reliability.

## Decision

### Project Constraints

- Build the system in Java as a set of microservices.
- Use Java without Spring, Spring Boot, or comparable application frameworks. Confirm with the mentor which mechanisms to implement directly and which supporting libraries are appropriate.

### Workload Assumptions

| Measure | Working assumption |
| --- | ---: |
| Daily active users | 1,000,000 |
| Concurrent online users at peak | 100,000 |
| Messages sent per active user per day on average | 20 |
| Incoming messages per second at peak | 2,000 |

These assumptions imply approximately 20 million messages per day. The peak rate is a separate design assumption.

### Quality Requirements

| Area | Requirement |
| --- | --- |
| Delivery latency | When both participants are online, the recipient should see the message within one second of the sender submitting it, at the assumed peak load. |
| Availability | Sending messages and opening chat history have a monthly availability target of 99.9%. |
| Durability and recovery | Chat history and accepted messages survive a service restart. Brief interruptions are acceptable. Delivery of accepted messages resumes after recovery, and recipients who were offline can read their messages when they return. |
| Authentication and authorization | The system authenticates users and checks their permissions. Only authenticated chat participants can read or send messages in an existing direct chat. |
| Logging and observability | The system provides logs and enough visibility for operators to understand its current state and investigate failures. |
| Message ordering | Chat history is displayed chronologically. Messages from each participant retain the order in which that participant sent them. |

## Consequences

- Use the expected load and quality targets to compare designs and plan a load test.
- Short outages are acceptable within the 99.9% availability target. The system must keep accepted messages and deliver them after it recovers.
- Review the assumptions and targets after load testing or if we find a failure that affects the design.

## Open Questions

- What percentage of messages must meet the one-second target, and how will monthly availability be measured?
- How should the chat order nearly simultaneous messages from different participants, and what should happen when a sender retries?
- Which failures beyond a service restart are covered by the recovery guarantee?

## Alternatives Considered

The proposed targets and workload assumptions establish an initial baseline for architecture review. Alternative targets have yet to be evaluated.
