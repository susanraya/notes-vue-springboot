# Data Model

<!-- sdlc:auto:start entities -->
### note

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | string (uuid) | True | — | False |
| text | string (plain text body) | False | — | False |
| last_edited_at | number (epoch ms) / ISO timestamp | False | — | False |
| created_at | number (epoch ms) / ISO timestamp | False | — | False |
<!-- sdlc:auto:end entities -->

<!-- sdlc:auto:start relationships -->
_No relationships recorded._
<!-- sdlc:auto:end relationships -->

<!-- sdlc:auto:start er-diagram -->
```mermaid
erDiagram
  note {
    string__uuid_ id PK
    string__plain_text_body_ text
    number__epoch_ms____ISO_timestamp last_edited_at
    number__epoch_ms____ISO_timestamp created_at
  }
```
<!-- sdlc:auto:end er-diagram -->
