<!-- sdlc:auto:start adr -->
# ADR-0001: Use Vue 3 for Frontend

Status: Accepted  
Date: 2026-12-11

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- Vue 3
- React
- Svelte

## Decision Outcome

Chosen option: Vue 3, because The whole product is a single responsive SPA that manages notes locally; Vue 3's reactivity and single-file components suit the small list/editor/search UI and the responsive desktop/mobile layout (US-010).

## Consequences

Vue 3 (Composition API) with a Vite build; no SSR needed since the app is a static, offline-first SPA.
<!-- sdlc:auto:end adr -->