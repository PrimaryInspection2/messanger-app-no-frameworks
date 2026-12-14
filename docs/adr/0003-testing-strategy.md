# ADR 0003 — Testing strategy for the first implementation

**Date** 2026-12-14 · **Status** Accepted

## Context

The first implementation needs to let two users start a direct chat, read its history, and reply. We need repeatable checks for Java rules, for how the backend works with real dependencies, and for what both users see in the browser. The [direct chat use cases](../requirements/use-cases/direct-chat.md) define the expected behavior.

The backend is a [modular monolith](0002-start-with-a-modular-monolith.md). We want to write the initial tests in Java and run each check with the dependencies it needs.

## Decision

| Test level | What it checks | Chosen tools and setup |
| --- | --- | --- |
| Unit | Java rules in isolation, such as text message validation. | Use JUnit Jupiter to run tests and AssertJ for assertions. |
| Component | Persistence against a real database and backend behavior through HTTP. Check messages when a scenario crosses a messaging boundary. | Use Testcontainers for the dependencies needed by each test. Start the backend for HTTP checks. Use Citrus to send requests, verify responses, and check messages. |
| Browser end to end | The first direct chat scenario from both users' browsers. | Use Playwright for Java on a trial basis, with two isolated browser contexts. |

JUnit is familiar and meets the needs of the first unit tests. AssertJ makes checks on objects and collections easier to read.

Citrus gives component tests the same API for HTTP requests and their downstream results. Keep Citrus and its supporting libraries in Maven test scope.

Playwright and Selenium are both new to us. Review the Playwright choice after the first working browser test, based on setup effort, readability, and how the test runs in practice.

### Coverage reporting

Add JaCoCo when setting up the Java build. Use line coverage as the main report metric and branch coverage to inspect missed paths. Revisit a minimum threshold after seeing the first report.

## Alternatives considered

### TestNG

- **Pros** — Supports Java tests, groups, and configurable suites.
- **Cons** — Switching adds a different runner and setup to learn.
- **Why we passed** — JUnit Jupiter is familiar and supports the basic tests we need for the first implementation.

### Spock

- **Pros** — Offers readable specifications and data-driven tests for JVM code.
- **Cons** — Its test DSL adds Groovy to the project.
- **Why we passed** — The initial tests are simple Java rules. JUnit Jupiter is enough to express them.

### Built-in JUnit assertions

- **Pros** — Already available with JUnit Jupiter.
- **Cons** — Collection checks can require more setup or several separate assertions.
- **Why we passed** — We prefer AssertJ's fluent checks for cases such as comparing the contents and order of chat history.

### Start the full local Compose environment for component tests

- **Pros** — Exercises the services and their configuration together in the same setup used for local development.
- **Cons** — Starting the full setup can bring in services and state that a particular test does not use.
- **Why we passed** — A persistence check needs the database. An HTTP component test needs the running backend and the dependencies it actually uses. We can reuse Compose when a scenario needs to exercise the full setup.

### JDK HttpClient for HTTP tests

- **Pros** — Sends real HTTP requests using the Java standard library.
- **Cons** — The test has to do more work to extract the response data and express its assertions.
- **Why we passed** — Citrus lets us express the HTTP request and the expected response in the same API as the message checks.

### REST Assured and separate messaging clients

- **Pros** — REST Assured has a focused API for HTTP tests. A protocol-specific client gives direct control over how a test reads messages.
- **Cons** — A test that spans HTTP and messaging needs separate client APIs and its own consumer setup, polling, and validation.
- **Why we passed** — We compared both ways to write a scenario that sends an HTTP request and checks a Kafka message. We prefer the single API in the Citrus example and the shorter setup and validation code.

### Cypress

- **Pros** — Its command log and snapshots make browser tests easier to debug.
- **Cons** — Writing its tests adds JavaScript or TypeScript to the test stack.
- **Why we passed** — We want to write and maintain the initial tests in Java.

### Selenium WebDriver

- **Pros** — It supports Java and can run the same chat scenario with two independent sessions.
- **Cons** — Our scenario would manage two WebDriver sessions and express the wait for the updated chat list explicitly.
- **Why we passed** — Playwright offers both isolated contexts and assertions that wait for an expected UI state. That gives us a starting point for the trial. We based the choice on the APIs and our scenario. Practical experience from the first browser test will inform the review.

## Consequences

Automated tests let us check new code against expected behavior and catch regressions when we test a change. Unit tests check individual rules, component tests check the backend with its dependencies, and browser end-to-end tests check complete user flows. Together they give us confidence in the behavior covered by those tests.

The component tests need the infrastructure they exercise, and browser tests need a running application and browser. Citrus lets us describe HTTP and message checks in one scenario. Its HTTP support brings Spring Web into the test runtime. The JaCoCo report gives us a baseline for finding Java code that the tests have missed.
