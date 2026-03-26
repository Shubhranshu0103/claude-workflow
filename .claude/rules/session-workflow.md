# Session Logging Rules

## When working on any spec, maintain its session log

Every spec has a session log at `_sessions/<spec-slug>.md`. This file is your
persistent memory across context clears. Treat it as your notebook.

### When to append to the session log

1. **After creating or revising a plan** — summarize the approach and why it
   was chosen. If revising, explain what changed and why.

2. **Before a context clear** — write a "checkpoint" entry:
   - What has been completed so far
   - What is in progress (partially done work)
   - What is pending (not yet started)
   - Any decisions or discoveries made during this session
   - The current plan number and step you are on

3. **After each commit** — one line entry:
   - Commit description
   - Which plan step this addresses
   - Which spec requirement it satisfies

4. **When a plan is abandoned or revised** — explain:
   - Why the plan did not work
   - What was learned
   - What commits from the old plan are still valid
   - What needs to be reverted or changed

### When resuming after a context clear

Before doing any work, read these files in order:
1. `_specs/<spec-slug>.md` — to understand what you are building
2. `_sessions/<spec-slug>.md` — to understand where you left off
3. The latest plan in `_plans/<spec-slug>/` — to know your current approach

### Session log entry format

```markdown
## <Event type> (<YYYY-MM-DD HH:MM>)

<Content>
```

Event types: `Plan created`, `Plan revised`, `Checkpoint`, `Commit`, `Plan abandoned`, `Bug discovered`, `Decision`, `Question resolved`

### Rules

- Always append, never edit previous entries
- Keep entries concise — a few lines, not paragraphs
- Timestamp every entry
- If you discover a bug or make a decision that affects the plan, log it
  immediately, do not wait until the next natural checkpoint
- The session log is for your own use across context clears. Write it
  the way you would want to read it when resuming cold

## File structure

```
_specs/<slug>.md                    Spec: what and why
_plans/<slug>/001-initial.md        Plans: how (versioned)
_plans/<slug>/002-<revision>.md
_sessions/<slug>.md                 Session log: running narrative
```

## Spec relationships

Specs can reference each other in their front matter using:

- `depends-on` — cannot start until the other spec is complete
- `caused-by` — the other spec introduced this problem
- `extends` — builds on top of the other spec
- `child-of` — broken out of a larger spec
- `related-to` — loose connection for context

When you discover a relationship during work (e.g. you find a bug caused
by another spec), add it to the current spec's front matter AND log the
discovery in the session log.
