---
name: decisions
description: Review the Glob.AI decisions ledger — what was agreed, and what is still waiting on an answer.
argument-hint: "[project name or id]"
---


Review the Glob.AI (AI Pod Hub) project decisions ledger.

Scope: **$ARGUMENTS** — a project name or id. If empty, list the caller's
projects with `list_projects` — it opens no panel — and ask which one.

This is the **decisions ledger**, not the planning ladder's stage gates. They
share a word and nothing else: a stage gate is approved in the web app. If the
user means "approve the thing the pod is waiting on", they want a stage gate —
find it with `get_planning_ladder` and tell them that is where to approve it.

## Gather

1. `list_project_decisions` with `status="proposed"` — what is awaiting an
   answer. Each entry carries the question behind it and its response trail.
2. `list_project_decisions` with no status filter when the user wants the whole
   record, not just the open items.
3. `get_decision` for the full statement, origin and every response recorded.

## Report

Open items first, each with the question it came from, who is waiting, and what
it is attached to (a goal, an artifact sent for approval). Then the settled
record if it was asked for.

## Answering one

**`respond_to_decision` records the user themselves as having decided.** Never
call it without an explicit, specific instruction — "approve decision X" — from
the user in this conversation. Not on inference, not on a pattern from earlier
answers, not because the decision looks obvious. Confirm the exact decision and
the exact action (`approve` or `reject`) before calling, and pass their reason if
they gave one.

A decision that has already been answered is refused rather than absorbed, so a
`conflict` here means somebody else got there first — re-read it and report that
rather than retrying.

`update_decision` is not how you answer one. It amends or revokes a decision's
statement, and it is destructive. Same rule, and say plainly what will be
overwritten before you call it.
