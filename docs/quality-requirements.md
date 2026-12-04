# Quality requirements

Direct chat is the reference scenario for these proposed targets. Use the workload and targets to compare designs and plan load tests. Revisit them after testing or when a failure reveals a gap.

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
| Delivery latency | When both participants are online, the recipient should see the message within one second of the sender submitting it, at the assumed peak load. |
| Availability | Sending messages and opening chat history have a monthly availability target of 99.9%. |
| Durability and recovery | Chat history and accepted messages survive a service restart. Brief interruptions are acceptable. Delivery of accepted messages resumes after recovery. |
| Logging and observability | The system provides logs and enough visibility for operators to understand its current state and investigate failures. |

Access rules, message order, and behavior for offline recipients are defined in [Context and scope](context-and-scope.md#scope).

## Open questions

- What percentage of messages must meet the one-second target, and how will monthly availability be measured?
- How should the chat order nearly simultaneous messages from different participants?
- How will the system prevent retries from creating duplicate entries in chat history?
- Which failures beyond a service restart are covered by the recovery guarantee?