---
name: handoff
description: Use when Olle asks to hand off an approved spec, start a worker, or spin off work to a repo, an Orca worktree or another agent.
---

# Handoff

A handoff starts one visible Orca worker on one approved spec. After the launch you are finished with the work. Do not monitor the worker or wait for it.

## Before the launch

1. Read the spec header. If the status is not `approved`, stop and tell Olle.
2. If the header has no plan rule or no repo copy answer, ask Olle and write it in.
3. Repo work gets a new, independent worktree of the target repo. Work on the live machine runs in the real checkout, and its spec must say "plan needs approval".
4. Use Pi unless Olle names another agent. Pass a model or an effort only when Olle names one.

## Launch

Load `orca-cli` and follow its section on full handoffs. Send this prompt, with one choice from each bracket:

> You are the worker for a spec. Read it in full first: <absolute spec path>. If its status is not `approved`, stop and say so. The spec is the approved design, so do not brainstorm and do not reopen its decisions.
> [No plan is needed. | Write your plan to <absolute plan path>, then start without waiting for approval. | Write your plan to <absolute plan path>, show Olle a short summary, and wait for his approval before any other write.]
> [Commit the spec and the plan to the repo with the change. | Do not commit the spec or the plan to the repo.]
> Implement, verify and open a pull request. Ask Olle before a merge, a deploy, a message to a person, or any other write outside this checkout.
> Stop and ask Olle in this terminal when the plan cannot meet the spec, or when you need a decision the spec does not contain. Never message the session that started you.
> Your last step is to fill in `## Result` at the bottom of the spec: the date, the pull request link, what differs from the spec, and what is left for Olle.

For work with no pull request, replace "open a pull request" with what the spec delivers.

## After the launch

1. Write the worktree name and the agent in the handoff line of the spec.
2. If the work has a task note, add one line with the spec link.
3. Tell Olle where the worker runs, and stop.

If Olle asks for a missing `## Result`, write it from the pull request and the worker's terminal.
