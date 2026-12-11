<!-- sdlc:auto:start adr -->
# ADR-0003: Use PostgreSQL 16 for Database

Status: Accepted  
Date: 2026-12-11

## Context and Problem Statement

Which Database technology does the project use? Decided in architecture v1.

## Considered Options

- PostgreSQL 16
- none (browser storage only)

## Decision Outcome

Chosen option: PostgreSQL 16, because Named by the approved stack. By explicit design it stores no notes — all note data lives in the browser's IndexedDB on the one device (NFR-001).

## Consequences

PostgreSQL 16 is provisioned but unused for notes; this honours the stack while keeping the privacy promise that no note data leaves the device.
<!-- sdlc:auto:end adr -->