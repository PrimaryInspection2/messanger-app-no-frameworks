# Quality requirements

Direct chat is the reference scenario for these proposed targets. Use the workload assumptions and targets to compare designs. Revisit them if the expected workload changes or a failure reveals a gap.

## Workload assumptions

| Measure | Working assumption |
| --- | ---: |
| Daily active users | 1,000,000 |
| Concurrent online users at peak | 100,000 |
| Messages sent per active user per day on average | 20 |
| Incoming messages per second at peak | 2,000 |

These assumptions imply approximately 20 million messages per day. The peak rate is a separate design assumption.

## Quality targets

| Area | Requirement |
| --- | --- |
| Delivery latency | At the assumed peak load, at least 95% of valid direct chat send attempts must make the message visible to the recipient within one second of the sender submitting it, when both participants are online. A message that does not appear within one second counts against the target. |
| Availability | Sending messages and opening chat history have a monthly availability target of 99.9%. |
| Durability and recovery | Chat history and accepted messages survive a service restart or a temporary storage outage. Brief interruptions are acceptable. |
| Logging and observability | The system provides logs and enough visibility for operators to understand its current state and investigate failures. |

Access rules, message order, and behavior for offline recipients are defined in [Context and scope](context-and-scope.md#scope).

### Temporary storage outage

- If chat history cannot be loaded during the outage, the user sees that it is temporarily unavailable.
- The system can accept a new message during the outage only if it can safely preserve that message for later delivery. Otherwise, it rejects the send.
- When storage is available again, data saved before the outage is still available. Chat history can be loaded again, and delivery of accepted messages resumes.

## Open questions

- How will monthly availability be measured?
- How should the chat order nearly simultaneous messages from different participants?
- How will the system prevent retries from creating duplicate entries in chat history?
- Which other failures, such as permanent data loss, should the recovery guarantee cover?
