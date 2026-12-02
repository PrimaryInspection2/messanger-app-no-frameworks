# Context and scope

## Purpose

This is a Java pet project to design and build a text messenger. I am using it to develop the breadth and technical depth expected of a Principal Software Engineer.

## Learning goals

- Learn how to design the architecture of a distributed system, including how to define service boundaries and design individual services.
- Learn how different approaches to asynchronous programming and concurrency work in Java and when to use them.
- Understand how the technologies work under the hood.
- Learn more about databases and observability.
- Learn how to solve problems that arise under high load.

I will refine these goals as I learn more about the domain and the requirements.

## Scope

Build a messenger and make design decisions as if it will serve many users under high load.

## Out of scope

- Full production readiness and operating the messenger as a public application.
- The initial scope excludes deleting messages or chats, hiding chats, and clearing chat history (possible future extensions).

## Technical constraints

- Use the latest stable Java release when implementation starts. Use Maven for builds.
- Spring is excluded. The default is to avoid application frameworks so I can learn how the underlying mechanisms work.
- Keep the microservices in one repository. Each service is a standalone project with its own business logic, tests, and build and deployment configuration. Each service can be built, tested, and deployed independently.

## Development approach

Build the system in iterations. Early versions can use simpler implementations and temporary substitutes. Add capabilities and improve the design as the project grows and new problems come up.

Start with the business domain, use cases, and requirements. Use them to decide how to divide the system into services and which technologies and libraries to use.
