<!-- sdlc:auto:start adr -->
# ADR-0002: Use Spring Boot 4.1 for Backend

Status: Accepted  
Date: 2026-12-11

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- Spring Boot 4.1
- Quarkus
- none (pure static site)

## Decision Outcome

Chosen option: Spring Boot 4.1, because Named by the approved stack. In this local-only design it serves only a health/version endpoint and never touches note data, keeping the server trivial.

## Consequences

Spring Boot 4.1 brings a full server for what is effectively a static health check; the trade-off is accepted because the stack is fixed and the footprint stays minimal.
<!-- sdlc:auto:end adr -->