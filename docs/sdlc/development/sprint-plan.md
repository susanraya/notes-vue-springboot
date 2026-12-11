# Sprint Plan

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start sprints -->
## Sprint 1: Sprint 1

Stand up the local-storage foundation, the no-login entry point (with static hosting/health backend), note creation, and the plain-text-only constraint.

Capacity: 20 points · Committed: 18

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-001 | Story | Create a new plain-text note | 3 | frontend-agent | US-009 |
| US-004 | Story | Notes are plain text only | 2 | frontend-agent | US-001 |
| US-008 | Story | Open straight to the notes with no login or account | 8 | frontend-agent | — |
| ↳ US-008-T1 | Task | Implement no-login app entry routing | — | frontend-agent | — |
| ↳ US-008-T2 | Task | Implement health endpoint and static asset serving | — | backend-agent | — |
| ↳ US-008-T3 | Task | Set up AWS static hosting pipeline | — | devops-agent | — |
| US-009 | Story | Store notes locally on the one device | 5 | frontend-agent | — |

## Sprint 2: Sprint 2

Complete note editing/deletion, the recency-ordered list with previews and timestamps, search, responsive layout, and a no-billing verification pass.

Capacity: 20 points · Committed: 19

| Key | Type | Title | Points | Role | Depends on |
|---|---|---|---|---|---|
| US-002 | Story | Open and edit a note's text | 3 | frontend-agent | US-001, US-009 |
| US-003 | Story | Delete a note | 2 | frontend-agent | US-001 |
| US-005 | Story | See a flat list of notes, newest edited first | 3 | frontend-agent | US-001, US-009 |
| US-006 | Story | See a preview and last-edited timestamp for each note | 2 | frontend-agent | US-005 |
| US-007 | Story | Search across all notes by text | 3 | frontend-agent | US-005, US-006 |
| US-010 | Story | Use the app on desktop and mobile browsers | 5 | frontend-agent | US-001, US-002, US-003, US-005, US-006, US-007 |
| US-011 | Story | Use the app free with no payments and no sync | 1 | qa-agent | — |

## Unscheduled

_Nothing unscheduled._
<!-- sdlc:auto:end sprints -->
