<!-- Title: type(area): what changes, in plain words. Example: fix(auth): keep people signed in after a refresh -->
<!-- Keep every heading, in this order. If one does not apply, write "None" and why, in one line. -->

## Description

<!-- What people will notice, in 1 to 3 sentences. Use a before/after table if it is clearer. -->

## Intent

<!-- The problem or request behind it, and the result you want. Link the issue if there is one. -->

## How it works

<!-- The approach, in a few bullets. Skip what the diff already shows. -->

## Diagram walkthrough

### System design

<!-- The parts involved and how they connect. Mark what is new or changed. -->

```mermaid
flowchart LR
  A["Part"] --> B["New or changed part"]
```

### Flow chart

<!-- The decisions the code makes. -->

```mermaid
flowchart TD
  A["Start"] --> B{"Decision?"}
  B -- "yes" --> C["Result"]
  B -- "no" --> D["Other result"]
```

### Sequence diagram

<!-- Who calls whom, in what order. -->

```mermaid
sequenceDiagram
  participant U as User
  participant S as Service
  U->>S: Request
  S-->>U: Response
```

## Key functions

| Function | Key inputs | Key outputs |
|---|---|---|
| `name()` in `path/to/file` | | |

## Before merging

<!-- Migrations, settings, other PRs that must go first, what to check, and how to undo it. -->

## Tests

<!-- What you ran and the result. Say what you did not test. -->

## Known, not changed

<!-- Limits and problems you know about and left alone, and questions for the reviewer. -->
