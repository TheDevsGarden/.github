<!-- Title: type(area): what changes, in plain words. Example: fix(auth): keep people signed in after a refresh -->
<!-- Keep every heading, in this order. If one does not apply, write "None" and why, in one line. -->

<!--
How to show things in this description: the show-me skill.
In its Mermaid example, --&gt;&gt; stands for the dashed arrow. Typed for real, it would end this comment.

---
name: show-me
description: Help the user understand the current topic visually with concise diagrams, code-shape sketches, and focused HTML artifacts.
disable-model-invocation: true
---

Help the user understand the current topic of conversation visually. Skip the preamble and keep prose brief. Pick the smallest view that makes the key point clear.

- Show logic or an algorithm as pseudocode:

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- Show runtime control flow as a call tree:

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- Show UI structure as a component tree, including state and module boundaries that matter:

```tsx
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- Show file responsibility or a broad refactor as a shallow file tree:

```text
src/
├── commands/       # parses user actions
├── sessions/       # owns session state
└── transport/      # sends API requests
```

- Show component interaction, control flow, or data flow with Mermaid:

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: choose command
    UI->>Daemon: send expanded prompt
    Daemon--&gt;&gt;UI: stream result
```

- Use `diff` when the point is what changes and the surrounding shape already exists. Match the diff shape to the topic.

For a component change:

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

For a file-layout change:

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # expands the slash command
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

For a call-tree or call-stack change:

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

For a state or control-flow change:

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

- Show the whole block when most of it is new, when omitted context would hide ownership or order, or when the user needs a copyable target shape:

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1)
  return `use the ${skillName} skill`
}
```

- For a visual UI, layout, state comparison, or concept too dense for Mermaid, write one focused HTML file — a diagram, an infographic, or a short slide deck, whichever fits the point. Match the product's colors, type, spacing, and components; use real labels and data; support desktop and mobile. Then open it for the user:

```
Bash(open path/to/show-me-{description}.html)
```

### guidance

Place each visual next to the short text it supports. Keep only the calls, files, props, states, and boundaries needed to answer the user's current question or the options to resolve the current discussion point.

You may use one of these, you may use several, it is unlikely you will use all of them. Use your judgement and don't overwhelm the user.
-->

## Description

<!-- What people will notice, in 1 to 3 sentences. Use a before/after table if it is clearer. -->

## Intent

<!-- The problem or request behind it, and the result you want. Link the issue if there is one. -->

## Related pull requests

<!-- Full URLs of the pull requests that make up the same feature, such as its backend, frontend or website half. Each one links back here. If this one stands alone, write "None". -->

| Pull request | What it does | Merge order |
|---|---|---|
| https://github.com/owner/repo/pull/123 | | Before, after or any order |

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

<!-- Migrations, settings, what to check, and how to undo it. -->

## Tests

<!-- What you ran and the result. Say what you did not test. -->

## Known, not changed

<!-- Limits and problems you know about and left alone, and questions for the reviewer. -->
