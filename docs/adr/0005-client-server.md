# ADR-0005: Client-server architecture

**Status:** Accepted
**Date:** 2026-12-02
**Deciders:** Warehouse final design

## Context

The warehouse system has screens for four job roles and a database that holds stock, orders, and staff. Professor North asked the design to name the overall architecture. The earlier stack ADR names Vue, Express, and MySQL, and it does not say which part is the client and which part is the server.

## Decision

The system is client-server.

- The client is the Vue app running in the worker's browser. It shows the screens and sends JSON.
- The server is the Express API. It checks the session and the role, then reads and writes MySQL.
- The browser never connects to MySQL.

This is one client and one server for the class. It is not a set of separate programs on the warehouse floor.

## Consequences

### Positive

- Every feature uses the same split: screen in `docs/ui`, route under `/warehouse`, rule enforced on the server.
- A hidden button is not the security check. The server still returns `401` or `403`.

### Negative / tradeoffs

- The scanner screen is still the same web client. It is not a separate handheld application.

## Alternatives considered

| Option | Why not |
|--------|---------|
| Browser talks to MySQL | The role rules would be bypassed. |
| A separate scanner app | The class stack is one Vue client. The scanner is a screen in that client. |

## Related artifacts

- [ADR-0001](0001-vue-express-mysql-stack.md)
- [C4 container](../architecture/c4-container.svg)
