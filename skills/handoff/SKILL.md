---
name: handoff
description: >-
  Write a short dated session note in dreams/ of the project repo and update
  context.md so the next chat can catch up. Use when the user says handoff,
  pause the sitting, or wants a session note for a new chat. Do not use for
  commits or project documents.
disable-model-invocation: true
---

# Session handoff

Write one markdown file in `dreams/` at the root of the project repo this sitting was about. Update `context.md` in that same repo. Do not commit unless asked.

## When

Only when the user asks for a handoff (or attaches this skill). Do not write a file at the end of every reply.

## Which repo

Use the git root of the project this sitting changed. In a workspace with several repos, do not write the note into `.agent` unless the sitting was about `.agent`. If the sitting changed more than one project repo, write one note in each.

## Folder and context file

1. If `dreams/` is missing at that repo root, create it.
2. If `context.md` is missing at that repo root, create it:

```markdown
# Context

## Where things stand

## Next
```

## File

`dreams/YYYY-MM-DD-short-slug.md`

- Date: calendar date of the last user message before the handoff request (`YYYY-MM-DD`).
- Slug: kebab-case topic of this chat, a few words.
- If that path already exists, update it. Do not overwrite a different day's file.

Read `dreams/` first. Link nothing unless a previous file in this folder is clearly the same thread.

## Template

```markdown
# <short title>

**Date:** YYYY-MM-DD

## Done

## Now

## Hold
```

- **Done:** What changed and the outcome. Counts and table names are fine. No passwords, identity numbers, or pasted private rows.
- **Now:** The next action, in order. If the user named a next-session focus, lead with that.
- **Hold:** Constraints and decisions from this sitting that are not already in `context.md`. Omit if empty.

Keep it short. Do not copy `context.md` into the dream note.

## Context file

In the same pass, update `context.md`:

- **Where things stand:** the outcome from Done, in a few lines.
- **Next:** the next action from Now.
- Add a lasting constraint from Hold only when a later session still needs it.

Leave the rest of an existing `context.md` as it is. The dated record stays in `dreams/`.

Do not commit unless asked.

Tell the user the dream file path and that `context.md` was updated.
