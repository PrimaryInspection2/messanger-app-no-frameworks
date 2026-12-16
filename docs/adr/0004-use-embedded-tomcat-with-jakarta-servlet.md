# ADR 0004 — Use embedded Tomcat with Jakarta Servlet

**Date** 2026-12-16 · **Status** Accepted

## Context

The first direct chat scenario needs a running HTTP backend so users can send messages and read chat history, and Citrus can test the same endpoints. We compared how a few chat routes would be set up and handled.

## Decision

Use **embedded Tomcat with Jakarta Servlet**. Start Tomcat from Java and register servlets and filters explicitly. The servlet container handles request dispatch. Our code reads the inputs, calls the use case, and writes the response.

## Alternatives considered

### JDK `HttpServer`

- **Pros** — Comes with the JDK and gives us direct control over request handling.
- **Cons** — We would handle HTTP method dispatch and add our own session mechanism if needed. Server-side WebSocket support requires a separate implementation.
- **Why we passed** — Servlet covers more of the web layer while keeping the setup explicit.

### Embedded Jetty with Jakarta Servlet

- **Pros** — Supports the same servlets and has WebSocket support.
- **Cons** — Uses its own APIs for startup and server configuration.
- **Why we passed** — Both fit the first scenario. We worked through the Tomcat setup and found no requirement that favors Jetty.

### Javalin

- **Pros** — Has concise routes, named path parameters, and JSON helpers.
- **Cons** — Ties the HTTP layer to Javalin’s API.
- **Why we passed** — A few servlet mappings cover the first routes.

### Standalone Tomcat

- **Pros** — Lets us manage the server and application separately.
- **Cons** — Adds a separate server setup and deployment step.
- **Why we passed** — The backend and its tests can start the embedded server directly.

## Consequences

The backend starts its own servlet container, and Citrus can test it over HTTP. We maintain the Tomcat dependency and own JSON handling, error responses, and calls into the application. Tomcat gives us the option to use HTTP sessions or add its WebSocket module when needed.
