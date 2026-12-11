# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Core ability to create, open, edit and delete plain-text notes, each note being a single plain-text body with no title, tags, folders, formatting or attachments.

Goal: deliver the core CRUD actions on plain-text notes that are the reason the app exists. Story keys: US-001, US-002, US-003, US-004 (full story/AC content attached verbatim to this document, not restated here).

**Related:** US-001, US-002, US-003, US-004

### EPIC-002 · approved · source: planning:EPIC-002

A flat list of notes ordered by most recently edited, each with a text preview and last-edited timestamp, plus full-text search across all notes.

Goal: let users browse and find notes without folders/tags, since notes have no title field (list shows preview + timestamp instead), and search across note text. Story keys: US-005, US-006, US-007 (full story/AC content attached verbatim to this document, not restated here).

**Related:** US-005, US-006, US-007

### EPIC-003 · approved · source: planning:EPIC-003

No login/accounts, local-only storage on one device, responsive web app for desktop and mobile, free with no payments, and explicitly no cloud backup or cross-device sync.

Goal: define how the app is reached and where its data lives, surfacing open assumptions about storage, platform, accounts and backup. Story keys: US-008, US-009, US-010, US-011 (full story/AC content attached verbatim to this document, not restated here).

**Related:** US-008, US-009, US-010, US-011

### SPRINT-1 · approved · source: plan:Sprint 1

Sprint 1 (capacity 20) stands up the local-storage foundation, the no-login entry point (with static hosting/health backend), note creation, and the plain-text-only constraint.

Plan v1, approved. Goal: "Stand up the local-storage foundation, the no-login entry point (with static hosting/health backend), note creation, and the plain-text-only constraint." Capacity: 20 points. Items inferred to belong here by matching goal text to story/task content: US-001 (create note, 3pts, frontend-agent), US-004 (plain-text-only constraint, 2pts, frontend-agent), US-008 (no-login entry, 8pts, frontend-agent) with its tasks US-008-T1 (no-login routing, frontend-agent), US-008-T2 (health endpoint + static asset serving, backend-agent), US-008-T3 (AWS static hosting pipeline, devops-agent), and US-009 (local storage, 5pts, frontend-agent). Item-to-sprint mapping is inferred from goal wording; the input's plan item list did not explicitly tag each item with a sprint number.

**Related:** US-001, US-004, US-008, US-008-T1, US-008-T2, US-008-T3, US-009

### SPRINT-2 · approved · source: plan:Sprint 2

Sprint 2 (capacity 20) completes note editing/deletion, the recency-ordered list with previews and timestamps, search, responsive layout, and a no-billing verification pass.

Plan v1, approved. Goal: "Complete note editing/deletion, the recency-ordered list with previews and timestamps, search, responsive layout, and a no-billing verification pass." Capacity: 20 points. Items inferred to belong here by matching goal text to story content: US-002 (edit note, 3pts, frontend-agent), US-003 (delete note, 2pts, frontend-agent), US-005 (recency-ordered list, 3pts, frontend-agent), US-006 (preview + timestamp, 2pts, frontend-agent), US-007 (search, 3pts, frontend-agent), US-010 (responsive layout, 5pts, frontend-agent), US-011 (no-billing/no-sync verification, 1pt, qa-agent). Item-to-sprint mapping is inferred from goal wording; the input's plan item list did not explicitly tag each item with a sprint number.

**Related:** US-002, US-003, US-005, US-006, US-007, US-010, US-011
<!-- sdlc:auto:end narrative -->
