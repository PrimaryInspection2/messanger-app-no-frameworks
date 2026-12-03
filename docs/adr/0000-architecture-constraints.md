# ADR 0000 — Architecture constraints for the learning project

**Date:** 2026-11-30  
**Status:** Accepted

## Context

This pet project is a way to practice distributed systems design in Java. We chose microservices at the start so we could work with independent deployments, traffic between services, and service-to-service communication. We also want to learn how the underlying mechanisms work. [Context and scope](../context-and-scope.md)

## Decision

- Build the messenger as microservices in one repository. Each service is a standalone project with its own business logic, tests, and build and deployment configuration. Each service can be built, tested, and deployed independently.
- Exclude Spring and Spring Boot. Avoid comparable application frameworks by default.

## Alternatives considered

No alternatives were considered. These constraints were chosen at the start to serve the learning goals.

## Consequences

- Developing and operating several services adds complexity to deployment, traffic handling, and communication. Working through that complexity is part of the project.
- The service boundaries and communication design will follow from the domain and requirements.
- Avoiding application frameworks keeps the underlying mechanisms visible. Which mechanisms to implement directly and which supporting libraries to use remain open.
