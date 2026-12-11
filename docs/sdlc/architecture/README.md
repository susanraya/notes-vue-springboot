# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-OVERVIEW-001 · approved · source: architecture:summary

Approved (v1) architecture: a fully client-side personal notes app. The Vue 3 SPA handles create, edit, delete, list, preview, and search; all note data lives only in browser IndexedDB on one device; no login; nothing leaves the device.

Spring Boot 4.1 and PostgreSQL 16 are named by the approved stack but hold no note data — backend serves only a trivial health/version endpoint and PostgreSQL stores nothing related to notes. SPA is hosted as static files on AWS (S3 + CloudFront). Cloud backup and cross-device sync are explicitly out of scope.

### ARCH-COMP-FRONTEND · approved · source: architecture:component:frontend

Notes SPA (Vue 3) is the entire application: create/open/edit/delete plain-text notes, flat list newest-edited-first with preview and last-edited timestamp, in-memory text search, and a responsive desktop/mobile layout.

Reads and writes all data through the local store only; no server round-trips for note data.

**Related:** US-010

### ARCH-COMP-LOCALSTORE · approved · source: architecture:component:local_store

Browser Local Store, implemented as Browser IndexedDB via Dexie, is the sole persistence layer for notes (text, last-edited timestamp) on the one device.

No note data is sent off the device. Clearing browser data loses the notes — this is an accepted risk per the approved design.

### ARCH-COMP-BACKEND · approved · source: architecture:component:backend

Static/Health Backend (Spring Boot 4.1) exists only to satisfy the approved stack requirement.

Holds no notes; serves only a health/version endpoint. No note data flows through it.

### ARCH-COMP-DATABASE · approved · source: architecture:component:database

PostgreSQL 16 is named only to satisfy the approved stack and stores no note data.

All notes live in the browser's local storage per the privacy-and-simplicity design (NFR-001 per the technology decision rationale).

**Related:** NFR-001

### ARCH-PATH-CREATE · approved · source: architecture:critical_path:create_and_save

User creates a blank note, types plain text, and the note is persisted to IndexedDB; saving stamps the last-edited time.

A note left completely empty is discarded (not saved).

### ARCH-PATH-EDIT · approved · source: architecture:critical_path:open_edit_reorder

User opens an existing note, edits text, and on save the content and last-edited timestamp update.

After save, the note moves to the top of the newest-edited-first list.

### ARCH-PATH-SEARCH · approved · source: architecture:critical_path:search

User types a search term; the list filters in-memory to notes whose text contains the term.

Shows an empty-state message when there is no match; restores the full ordered list when the search term is cleared.

### ARCH-ENTITY-NOTE · approved · source: architecture:entity:note

The sole data entity is Note, with fields: id, text, last_edited_at, created_at.

Persisted entirely in the browser's IndexedDB via Dexie; no corresponding server-side table holds this data despite PostgreSQL being present in the stack.

### ARCH-ENDPOINT-HEALTH · approved · source: architecture:endpoint:GET /health

GET /health is a liveness/version check for the Spring Boot backend, returning status and build version.

No note data is involved in this endpoint; it is the only endpoint named in the architecture.

### ARCH-DEPLOY-NODES · approved · source: architecture:deployment_nodes

Three deployment nodes: SPA static hosting on AWS S3 + CloudFront (Vue 3 build); a Backend Service on AWS Elastic Beanstalk or ECS Fargate running the JVM/Spring Boot 4.1 health service; and PostgreSQL 16 on AWS RDS.

Backend and RDS nodes exist only to satisfy the approved stack; neither carries note data. No note data crosses the network in normal operation.

### ARCH-TECH-FRONTEND · approved · source: architecture:technology_decision:frontend

Vue 3 chosen over React and Svelte for the SPA.

Rationale: the whole product is a single responsive SPA managing notes locally; Vue 3's reactivity and single-file components suit the small list/editor/search UI and the responsive desktop/mobile layout (US-010).

**Related:** US-010

### ARCH-TECH-BACKEND · approved · source: architecture:technology_decision:backend

Spring Boot 4.1 chosen; alternatives considered were Quarkus or no backend at all (pure static site).

Named by the approved stack. In this local-only design it serves only a health/version endpoint and never touches note data, keeping the server trivial.

### ARCH-TECH-DATABASE · approved · source: architecture:technology_decision:database

PostgreSQL 16 chosen; the only alternative considered was none (browser storage only).

Named by the approved stack. By explicit design it stores no notes — all note data lives in the browser's IndexedDB on the one device (NFR-001).

**Related:** NFR-001

### ARCH-TECH-CLOUD · approved · source: architecture:technology_decision:cloud

AWS chosen over Netlify and GitHub Pages for hosting.

Hosting only needs to serve static SPA files cheaply (S3 + CloudFront) alongside an idle Spring Boot service and RDS instance to satisfy the stack; AWS covers all of this within the free/no-cost-to-users goal.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| frontend | Notes SPA | Vue 3 | Entire app: open straight to notes, create/open/edit/delete plain-text notes, flat list newest-edited first with preview and last-edited timestamp, in-memory text search, responsive desktop/mobile layout. Reads/writes all data through the local store only. | local_store |
| local_store | Browser Local Store | Browser IndexedDB (via Dexie) | Client-side persistence of notes (text, last-edited timestamp) in the browser's IndexedDB on the one device. No note data is sent off the device; clearing browser data loses the notes (accepted risk). | — |
| backend | Static/Health Backend | Spring Boot 4.1 | Named to satisfy the approved stack. Holds no notes; serves only a health/version endpoint. No note data flows through it. | database |
| database | PostgreSQL (unused for notes) | PostgreSQL 16 | Named only to satisfy the approved stack; stores no note data because all notes live in the browser's local storage per the privacy-and-simplicity design. | — |

```mermaid
graph TD
  c_frontend["Notes SPA"]
  c_local_store["Browser Local Store"]
  c_backend["Static/Health Backend"]
  c_database["PostgreSQL (unused for notes)"]
  c_frontend --> c_local_store
  c_backend --> c_database
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### Create and save a note

User creates a blank note, types plain text, and the note is persisted to IndexedDB. A note left completely empty is discarded. Saving stamps the last-edited time.

- **Components:** frontend, local_store
- **Modules:** NoteEditor.vue, notesStore.ts, db.ts
- **Key functions:** createDraft(), saveNote(text), discardIfEmpty(draft), db.notes.put(note)

```mermaid
sequenceDiagram
  participant U as User
  participant E as NoteEditor
  participant S as notesStore
  participant D as IndexedDB
  U->>E: Click new note and type text
  E->>S: saveNote(text)
  alt text is empty
    S-->>E: discard draft - not saved
  else has text
    S->>D: put note with lastEdited now
    D-->>S: ok
    S-->>E: note saved, appears top of list
  end
```

### Open, edit and reorder

User opens an existing note, edits text, save updates content and last-edited timestamp, and the note moves to the top of the newest-edited-first list.

- **Components:** frontend, local_store
- **Modules:** NoteEditor.vue, NotesList.vue, notesStore.ts, db.ts
- **Key functions:** openNote(id), updateNote(id, text), db.notes.put(note), listByLastEditedDesc()

```mermaid
sequenceDiagram
  participant U as User
  participant L as NotesList
  participant E as NoteEditor
  participant S as notesStore
  participant D as IndexedDB
  U->>L: Tap a note
  L->>E: openNote(id)
  E->>D: get note by id
  D-->>E: note text
  U->>E: Edit text
  E->>S: updateNote(id, text)
  S->>D: put note with lastEdited now
  D-->>S: ok
  S->>L: refresh list ordered by lastEdited desc
  L-->>U: edited note shown at top
```

### Search across notes

User types a search term; the list filters to notes whose text contains the term, shows an empty-state message on no match, and restores the full ordered list when cleared.

- **Components:** frontend, local_store
- **Modules:** SearchBar.vue, NotesList.vue, notesStore.ts, db.ts
- **Key functions:** search(term), filterByText(notes, term), db.notes.toArray()

```mermaid
sequenceDiagram
  participant U as User
  participant B as SearchBar
  participant S as notesStore
  participant D as IndexedDB
  U->>B: Type search term
  B->>S: search(term)
  S->>D: read all notes
  D-->>S: notes
  S->>S: filter by text contains term
  alt no matches
    S-->>B: show no matching notes
  else matches
    S-->>B: show filtered list
  end
  U->>B: Clear term
  B->>S: search(empty)
  S-->>B: full list ordered by lastEdited desc
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| SPA Static Hosting | AWS S3 + CloudFront | Static files (Vue 3 build) | CDN edge caching; serverless scale | dev |
| Backend Service | AWS Elastic Beanstalk (or ECS Fargate) | JVM, Spring Boot 4.1 | Single small instance; no load (holds no notes) | dev |
| PostgreSQL | AWS RDS for PostgreSQL 16 | PostgreSQL 16 | Single smallest instance; stores no note data | dev |

| Source | Target | Protocol |
|---|---|---|
| SPA Static Hosting | Backend Service | HTTPS |
| Backend Service | PostgreSQL | TCP/JDBC (TLS) |

```mermaid
graph LR
  n_SPA_Static_Hosting["SPA Static Hosting<br/>AWS S3 + CloudFront"]
  n_Backend_Service["Backend Service<br/>AWS Elastic Beanstalk (or ECS Fargate)"]
  n_PostgreSQL["PostgreSQL<br/>AWS RDS for PostgreSQL 16"]
  n_SPA_Static_Hosting -->|"HTTPS"| n_Backend_Service
  n_Backend_Service -->|"TCP/JDBC (TLS)"| n_PostgreSQL
```
<!-- sdlc:auto:end deployment-view -->

<!-- sdlc:auto:start decisions -->
## Architecture Decisions

| Layer | Choice | ADR |
|---|---|---|
| Frontend | Vue 3 | [ADR-0001](adr/frontend.md) |
| Backend | Spring Boot 4.1 | [ADR-0002](adr/backend.md) |
| Database | PostgreSQL 16 | [ADR-0003](adr/database.md) |
| Cloud | AWS | [ADR-0004](adr/cloud.md) |
<!-- sdlc:auto:end decisions -->

<!-- sdlc:auto:start links -->
## Related Documents

- [Data Model](data-model.md)
- [API Specification](api/openapi.yaml)
- [Architecture Decision Records](adr/README.md)
<!-- sdlc:auto:end links -->
