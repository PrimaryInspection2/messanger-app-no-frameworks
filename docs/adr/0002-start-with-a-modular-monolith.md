# ADR 0002 — Start with a modular monolith

**Date** 2026-12-11 · **Status** Accepted

## Context

The first implementation needs to let two users start a direct chat, read the saved history, and reply. The project is still learning which parts might need independent scaling, deployment, or failure isolation. Starting with one backend deployment lets us build and test the user scenario while the module boundaries take shape. [Direct chat use cases](../requirements/use-cases/direct-chat.md)

## Decision

Use a modular monolith in one repository. Build and deploy the backend as one application. Use the agreed [domain ownership boundaries](0001-domain-ownership-boundaries.md) to guide the code and refine the shape of the modules as implementation progresses.

## Alternatives considered

### Independently deployed services

- **Pros** — A service can scale and release on its own schedule. Separate processes can help isolate failures.
- **Cons** — Multiple deployments add operational work. Network calls add latency and failure paths between parts of the application.
- **Why we passed** — We can deliver and test the first direct chat scenario with one backend deployment. Separate releases, scaling, or failure isolation would need a concrete requirement or an observed problem to justify the extra work.

## Consequences

Backend modules deploy together and share process resources. The code keeps clear owners for domain rules and data. A module can become a separate deployment if a concrete need justifies the cost of the split.
