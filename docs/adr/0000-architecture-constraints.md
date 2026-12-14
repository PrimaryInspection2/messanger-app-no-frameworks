# ADR 0000 — Architecture constraints

**Date** 2026-11-30 · **Status** Accepted

## Context

The project is a way to learn how software works under the hood while building a Java messenger. The [project scope](../requirements/scope.md) lists the learning goals and build constraints.

## Decision

Exclude Spring and Spring Boot. Avoid comparable application frameworks by default. Choose supporting libraries when a scenario needs them.

## Consequences

The implementation can expose the behavior that application frameworks usually handle. The project must decide which parts to implement directly and which supporting libraries to use.
