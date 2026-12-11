# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-STACK-001 · approved · source: requirements:technology stack

Product owner approved an exact technology stack: Spring Boot 4.1 backend, AWS cloud, PostgreSQL 16 database, Vue 3 frontend. Design must use exactly these, no substitutions.

- Backend: Spring Boot 4.1.
- Cloud: AWS -- only cloud option offered; needed to serve the static one-page app cheaply, since the app keeps no data on a server.
- Database: PostgreSQL 16 -- only database option offered, but notes are deliberately not stored here; named only to satisfy the stack.
- Frontend: Vue 3.

### REQ-SERVICES-001 · approved · source: requirements:technology stack (rationale)

Clarifies how the approved stack is actually used at runtime versus what it nominally includes.

- AWS hosting serves only static files for the one-page app; it never holds a single note.
- PostgreSQL 16 is named to satisfy the stack requirement but is not used to store notes.
- The real store for note text and metadata is the browser's own storage (IndexedDB/localStorage) inside the Vue 3 frontend.
- Spring Boot backend is part of the approved stack; the input does not state what server-side role it plays beyond satisfying the stack choice.

**Related:** REQ-STACK-001

### REQ-SCOPE-001 · approved · source: requirements:scope

Defines delivery scope: a lightweight set of local note-taking capabilities, explicitly excluding cloud backup and cross-device sync.

In scope: create a new plain-text note; flat list of notes ordered by most recently edited; open and edit a note's text; delete a note; text search across all notes; note preview and last-edited timestamp in the list; plain-text-only notes (no titles, tags, folders or formatting); responsive layout for desktop and mobile browsers; no login or account; notes stored locally in the browser on one device; free to use with no payments or subscriptions.
Out of scope -- do not design or build: cloud backup and cross-device sync of notes.

### REQ-FEAT-OPENING-001 · approved · source: requirements:functional:Opening the app

The app must load directly into the notes list with no authentication step of any kind.

Open straight to notes: when the app loads it shows the notes list immediately, with no login, sign-up, account creation, or any step asking for credentials. The user is never asked to register or sign in.

### REQ-FEAT-LIST-001 · approved · source: requirements:functional:Notes list

Notes are shown in a single flat list, newest-edited first, each identified by a text preview and timestamp, and re-sorted whenever a note is edited.

- Flat list newest first: all notes in a single flat list, no folders/notebooks/tags, most recently edited at top; empty list state lets the user create their first note.
- Preview and last-edited time: each note shown via a text preview (first line/characters) plus last-edited time; no separate title field.
- List reorders on edit: saving an edited note moves it to the top of the list.

### REQ-FEAT-WRITING-001 · approved · source: requirements:functional:Writing notes

Covers creating, editing, and deleting plain-text notes, with notes restricted to plain text only.

- Create a new note: blank note, type plain text with no setup; saved once it has text; a fully empty note is not kept.
- Open and edit a note: full plain-text content shown in an editable area; changes saved locally and shown next time opened; last-edited time updates to current time.
- Delete a note: removes it from the list and from local browser storage; does not reappear on reopen.
- Plain text only: single body of plain text, no title, no rich-text formatting, no tags/folders/images/attachments.

### REQ-FEAT-FINDING-001 · approved · source: requirements:functional:Finding notes

Users can search note text; no matches shows a clear empty state, and clearing search restores the full sorted list.

Search across all notes: typing a search term shows only notes whose text contains that term. If nothing matches, the user is told there are no matching notes. Clearing the search shows the full list again, ordered by most recently edited.

### REQ-FEAT-PLATFORM-001 · approved · source: requirements:functional:Platform & storage

Every feature must be usable without any payment, subscription, or billing interaction.

Free with no payments: every feature of the app can be used without being asked to pay, subscribe, or provide billing details.

### NFR-001 · approved · source: requirements:NFR-001

Privacy requirement: all note text and metadata must stay only in the browser's own storage on the single device; nothing may be sent off-device.

[privacy] Notes stay on the one device: all note text and metadata must be kept only in the browser's own storage on the single device in use, and no note data may ever be sent to a server or off the device.

### NFR-002 · approved · source: requirements:NFR-002

Availability requirement: notes must persist across browser close/reopen on the same device.

[availability] Notes persist between sessions: notes saved in the browser must still be present after the user closes and reopens the browser on the same device.

### NFR-003 · approved · source: requirements:NFR-003

Accepted risk: no backup or sync means clearing browser data permanently loses notes with no recovery.

[availability] (accepted risk) No backup or sync; data loss accepted: the app deliberately has no cloud backup and no cross-device sync, so if the user clears the browser's data for the app, the notes are permanently lost and cannot be recovered.

### NFR-004 · approved · source: requirements:NFR-004

Accepted risk: no login or access control means anyone with device access can read or change notes; privacy relies on physical device control.

[security] (accepted risk) No login or access control: the app deliberately has no login, account, or authentication, so anyone with access to the browser on the device can read and change the notes; privacy relies solely on physical control of the device.

### NFR-005 · approved · source: requirements:NFR-005

Compatibility requirement: the app must be a responsive web page usable on both desktop and mobile browsers, with no native app required.

[compatibility] Works on desktop and mobile browsers: the app must run as a responsive web page that is usable and well laid out in both desktop and mobile browsers, with all actions working on small and large screens and no native iOS or Android app required.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-12-11

**Capabilities in scope:** Create a new plain-text note, Flat list of notes ordered by most recently edited, Open and edit a note's text, Delete a note, Text search across all notes, Note preview and last-edited timestamp in the list, Plain-text-only notes (no titles, tags, folders or formatting), Responsive layout for desktop and mobile browsers, No login or account — the app opens straight to the notes, Notes stored locally in the browser on the one device, No cloud backup or cross-device sync, Free to use with no payments or subscriptions

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | Spring Boot | — |
| cloud | AWS | You need somewhere to put the web page so people can open it in a browser; because the app keeps all data on the device, hosting only has to serve static files and never holds a single note. AWS is the only cloud option here and is more than capable of hosting a one-page app cheaply, keeping with your free, no-cost-to-users goal. |
| database | PostgreSQL | You deliberately chose to keep every note inside the browser on one device, with no server database and no backup — that is a core part of your simplicity-and-privacy promise. PostgreSQL is the only database option offered here, but your notes will not be stored in it; it is named only to satisfy the stack. The actual store is the browser's own storage (IndexedDB/localStorage) in the frontend. |
| frontend | Vue | — |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Managing Plain-Text Notes

The core ability to create, open, edit and delete plain-text notes. Each note is a single body of plain text with no separate title, tags, folders, formatting, images or attachments. These actions are the reason the app exists.

### US-001: Create a new plain-text note

**Priority:** critical

> As a person using the notes app, I want to create a new blank note and type plain text into it, so that I can quickly capture a thought without any setup.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | I have the app open | I choose to create a new note | an empty note opens ready for me to type plain text into it |
| AC-002 | I have typed text into a new note | the note is saved | it appears in the notes list and is stored locally in the browser |
| AC-003 | I create a note and leave it completely empty | I navigate away from it | the empty note is not retained as a saved note in the list |

### US-002: Open and edit a note's text

**Priority:** critical

> As a person using the notes app, I want to open an existing note and change its text, so that I can keep my notes up to date.

| ID | Given | When | Then |
|---|---|---|---|
| AC-004 | I have at least one note in the list | I open that note | its full plain-text content is shown in an editable area |
| AC-005 | I have a note open | I change its text | the updated text is saved locally and reflected the next time I open the note |
| AC-006 | I edit a note | the change is saved | the note's last-edited timestamp is updated to the current time |

### US-003: Delete a note

**Priority:** high

> As a person using the notes app, I want to delete a note I no longer need, so that my list only contains notes that still matter to me.

| ID | Given | When | Then |
|---|---|---|---|
| AC-007 | I have a note I want to remove | I delete that note | it is removed from the list and from local browser storage |
| AC-008 | I have deleted a note | I reopen the app | the deleted note does not reappear in the list |

### US-004: Notes are plain text only

**Priority:** high

> As a person using the notes app, I want notes to hold only plain text with no titles, tags, folders, formatting or attachments, so that the app stays simple and distraction-free.

| ID | Given | When | Then |
|---|---|---|---|
| AC-009 | I am editing a note | I enter my content | the note accepts only a single body of plain text, with no separate title field, no rich-text formatting, and no option to add tags, folders, images or attachments |

## EPIC-002: Browsing and Finding Notes

The flat list of notes ordered by most recently edited, each shown with a text preview and a last-edited timestamp, plus text search across all notes. Assumption surfaced here: notes have no separate title field, so the list shows a text preview (first line/characters) and a timestamp.

### US-005: See a flat list of notes, newest edited first

**Priority:** critical

> As a person using the notes app, I want to see all my notes in a single flat list ordered by most recently edited, so that the notes I am working on are easiest to reach.

| ID | Given | When | Then |
|---|---|---|---|
| AC-010 | I have several notes | I open the app | all notes are shown in one flat list with no folders, notebooks or tags, ordered with the most recently edited note first |
| AC-011 | I edit any note in the list | the edit is saved | that note moves to the top of the list as the most recently edited |
| AC-012 | I have no notes yet | I open the app | the list is empty and I am able to create my first note |

### US-006: See a preview and last-edited timestamp for each note

**Priority:** high

> As a person using the notes app, I want each note in the list to show a text preview and when it was last edited, so that I can recognise a note without opening it, even though notes have no title.

| ID | Given | When | Then |
|---|---|---|---|
| AC-013 | a note contains text | it appears in the list | it shows a preview taken from the note's text (its first line or first characters) together with its last-edited timestamp |
| AC-014 | notes have no separate title field | I look at the list | each note is identified only by its text preview and timestamp |

### US-007: Search across all notes by text

**Priority:** high

> As a person using the notes app, I want to search the text of all my notes, so that I can find a note quickly when the list grows.

| ID | Given | When | Then |
|---|---|---|---|
| AC-015 | I have multiple notes | I enter a search term | the list shows only notes whose text contains that term |
| AC-016 | a search term matches no note text | the search is run | I am shown that there are no matching notes |
| AC-017 | I clear the search term | the search is empty | the full flat list of notes is shown again, ordered by most recently edited |

## EPIC-003: Access, Platform and Local Storage

How the app is reached and where data lives: no login or account, straight into the notes; responsive web app for desktop and mobile browsers; notes stored locally on the one device for privacy; free with no payments; and no cloud backup or cross-device sync (explicitly out of scope). Open assumptions about storage, platform, accounts and backup are surfaced here.

### US-008: Open straight to the notes with no login or account

**Priority:** critical

> As a person using the notes app, I want the app to open directly to my notes with no login, account or sign-up, so that I can start taking notes immediately with nothing in the way.

| ID | Given | When | Then |
|---|---|---|---|
| AC-018 | I open the app on my device | it loads | I see my notes list immediately with no login, account creation or authentication step |
| AC-019 | the app has no concept of accounts or users | I use it | I am never asked to register, sign in, or enter credentials of any kind |

### US-009: Store notes locally on the one device

**Priority:** critical

> As a person keeping private personal notes, I want my notes stored locally in this browser on this device only, so that my data never leaves my device and stays private.

| ID | Given | When | Then |
|---|---|---|---|
| AC-020 | I create or edit notes | they are saved | they are stored in client-side browser storage (such as localStorage or IndexedDB) on this one device, with no server-side database and no data sent off the device |
| AC-021 | I have saved notes and then close and reopen the browser on the same device | I open the app again | my previously saved notes are still present |
| AC-022 | I clear the browser's data for the app | I reopen the app | the notes are gone, because local storage is the only place they are kept and there is no backup |

### US-010: Use the app on desktop and mobile browsers

**Priority:** high

> As a person using the notes app, I want a responsive layout that works on both desktop and mobile browsers, so that I can use my notes comfortably on whatever device's browser I open.

| ID | Given | When | Then |
|---|---|---|---|
| AC-023 | I open the app in a desktop browser | the page loads | the notes list, editor and search are usable and laid out for a larger screen |
| AC-024 | I open the app in a mobile browser | the page loads | the layout adapts to the smaller screen and all actions (create, edit, delete, search) remain usable |
| AC-025 | the product is a responsive web app | I want to use it | it runs in a browser and does not require installing a native iOS or Android app |

### US-011: Use the app free with no payments and no sync

**Priority:** medium

> As a person using the notes app, I want the app to be free to use, with no cloud backup or cross-device sync, so that there are no costs, accounts or data leaving my device, in line with the app's simplicity and privacy goals.

| ID | Given | When | Then |
|---|---|---|---|
| AC-026 | I use any feature of the app | I create, edit, delete or search notes | I am never asked to pay, subscribe or provide billing details |
| AC-027 | cloud backup and cross-device sync are out of scope | I use the app on another device or browser | my notes do not appear there, because notes are stored only on the one device with no backup or sync |
<!-- sdlc:auto:end epics -->
