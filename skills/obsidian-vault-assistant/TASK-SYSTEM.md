# Task Note Mechanics — Schema v2

Read this before creating or editing a note in `Tasks/`.

## Filename and title

The filename is the readable task title. Use `Prefix — Action phrase` and preserve the exact phrase in `title`. The filename is the title with `/` replaced by `-` and the characters `: * ? " < > | # ^ [ ] \` removed. When you change a title, rename the file to match. Common prefixes are `Arrive`, `Builder Platform`, `Tenderdesk`, `imeto`, `Decksmith`, `Fidelio`, `Research`, and `Personal`. The prefix decides `area`, and `area` decides `axis`.

## Frontmatter

```yaml
type: Task
schema_version: 2
id: "<UUID>"
title: <short title>
status: available | committed | done | dropped
created: YYYY-MM-DD        # may be blank on migrated history
area:                      # title prefix when it is a known area
axis: professional | personal   # follows from area
committed_at:              # required while committed, absent otherwise
closed:                    # required for done/dropped
next_action:               # the first concrete step
outcome:                   # what done looks like
due:                       # a hard date only
blocked:                   # who or what the task waits on
repo:                      # repository the work belongs to
links:                     # related notes
```

Omit a field that has no value. Keep one parseable frontmatter block. Double-quote values containing `: `, a leading `#`/`[`/`{`, or wikilinks.

| Field | Purpose |
|---|---|
| `next_action` | The first concrete step. |
| `outcome` | What done looks like. |
| `due` | A hard date only. |
| `blocked` | Who or what the task waits on. It is context, not a status. |

Put background in a `## Context` section of the note body, and decisions and findings below it. `completed` and `review_after` are invalid legacy fields. `acceptance`, `context`, `size`, `tags`, `last_reviewed`, `commitment_cycle` and `commitment_until` are removed fields. The linter reports any that remain.

## Create a note

Write the file in `Tasks/` with `type`, `schema_version`, `id`, `title`, `status: available` and `created`. Generate the `id` with `uuidgen | tr 'A-Z' 'a-z'`, and never copy one from another note. Add `area` and `axis` from the prefix.

`Arrive`, `Builder Platform`, `imeto`, `Decksmith`, `Tenderdesk` and `Fidelio` are `professional`. `Personal` is `personal`. `Research` has an `area` and no `axis`. A title with another prefix or none has neither. The linter rejects any other axis value.

Oek reads these notes to match meetings to tasks. It reads the file again before each write, so notes can be edited while Oek runs. Keep the `<!-- oek-entry -->` blocks in older notes unchanged.

## Status

| Status | Meaning | Date field |
|---|---|---|
| `available` | captured and eligible | none |
| `committed` | the operator works on it now | `committed_at` |
| `done` | complete | `closed` |
| `dropped` | abandoned on purpose | `closed` |

Only the operator changes a status. He states it in the conversation, and the session writes the status and its date in one edit. `closed` is a date. `committed_at` is a timestamp with a time zone, from `date -u +%Y-%m-%dT%H:%M:%S+00:00`, because Oek fails on a plain date. Remove `committed_at` when the task is no longer `committed`, and remove `closed` when a task is reopened. A worker result or a merged pull request is evidence for the operator, not a status change. The assistant can suggest a change.

A `committed` task stays that way until the operator changes it. Nothing expires.

Tasks closed before the 2026-09-21 cutover can have a blank `closed` date, because the real date is unknown, and the linter counts them in one line. A migrated `committed` task without a trustworthy `committed_at` carries `revision_required: true` until the operator reviews it. Never invent a date.

## Work on a task

When a handoff starts, add one line to the note body with the full spec path, `[[docs/<repo>/specs/<file>]]`. The outcome goes under `## Result` in the spec, not on the task. Work with no spec is recorded on the note itself.
