---
name: obsidian-vault-assistant
description: "Use when managing the OEK Obsidian vault: creating or editing task notes, source ingest, wiki query, or vault lint."
---

# OEK Vault Assistant

The vault is the operator's control tower. Keep task operations separate from the `Wiki/` knowledge layer. Durable knowledge belongs in `Wiki/`; transient agendas, checklists, and working notes belong in the task body or `Logs/`.

Vault path, always quoted:

```bash
"/Users/ollekruber/Library/Mobile Documents/iCloud~md~obsidian/Documents/Oek Vault"
```

## Task contract

Read [`TASK-SYSTEM.md`](TASK-SYSTEM.md) before you create or edit a task note.

- Statuses are `available | committed | done | dropped`.
- The assistant creates and edits notes directly. A new note starts as `available`.
- Only the operator changes a status. When he states a change in the conversation, write the status and its date. Never infer a change from a handoff, a pull request or a worker result.
- `outcome` and `next_action` are optional.
- `blocked` is context, not a status.

For work in a repo, use the `handoff` skill. It needs an approved spec, and the task note gets one line with the spec link.

## Knowledge layer

`Wiki/` holds durable reference. `Wiki/Sources/` keeps raw captures immutable after capture. Transient task byproducts stay on the task. Read [`KNOWLEDGE.md`](KNOWLEDGE.md) for ingest/query rules; use `web-capture` for gated sources and `guided-read` when explicitly requested.

## Lint

```bash
python3 "$HOME/.agents/skills/obsidian-vault-assistant/tools/lint.py" "/Users/ollekruber/Library/Mobile Documents/iCloud~md~obsidian/Documents/Oek Vault"
```

The linter checks schema version, status, UUID presence and uniqueness, commitment and closure fields, dates, title/filename alignment, symlinks, managed frontmatter, structure, links, and the wiki layer. Migrated committed tasks with `revision_required: true` may lack `committed_at` and are informational. Apply fixes only with approval.

## Integrity rules

- Every task has `schema_version: 2`, a unique UUID `id`, an allowed status, and an aligned title/filename.
- `completed` and `review_after` are invalid legacy fields.
- Committed tasks carry commitment metadata, except migrated `revision_required` items awaiting human review.
- Done/dropped tasks carry a valid `closed` date, except tasks closed before the 2026-09-21 cutover whose closure date is unknown. Never invent one.
- Symlinks are forbidden in managed vault content; frontmatter must remain parseable and singular.
- Root holds primitives only; no `Untitled` notes, zero-byte files, or subfolders in `Tasks/`.
- Quote the vault path, archive instead of deleting, and preserve vault/wiki separation.
