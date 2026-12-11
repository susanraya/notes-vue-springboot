<!-- sdlc:auto:start adr -->
# ADR-0004: Use AWS for Cloud

Status: Accepted  
Date: 2026-12-11

## Context and Problem Statement

Which Cloud technology does the project use? Decided in architecture v1.

## Considered Options

- AWS
- Netlify
- GitHub Pages

## Decision Outcome

Chosen option: AWS, because Hosting only has to serve static SPA files cheaply (S3 + CloudFront) with an idle Spring Boot service and RDS to satisfy the stack; AWS covers all of this within the free/no-cost-to-users goal.

## Consequences

AWS is heavier than a pure static host, but it is the approved cloud and S3+CloudFront keeps the static delivery cheap.
<!-- sdlc:auto:end adr -->