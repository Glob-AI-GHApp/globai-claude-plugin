---
name: status
description: Glob.AI status — what needs you and what has happened, across your projects or for one. Read-only.
argument-hint: "[project name or id; omit for everything]"
---


Report the current state of work in Glob.AI (AI Pod Hub).

Scope: **$ARGUMENTS** — a project name, a project id, or empty for everything
the caller can see.

**This command is read-only. Call no tool that writes.**

## Gather

**One call per question.** A host that renders views opens one panel per call,
so a second read about the same thing shows the same panel twice.

- **No project named** → `get_status`, once. It returns the caller's pending
  actions — decisions awaiting their answer, plans and review gates awaiting
  approval, deliverables awaiting review, failed goals — and recent activity
  across every project they can read, each tagged with its project and
  organization. It is usually the whole answer; do not fan out per project.
- **A project named or identified** → `get_dashboard_overview`, once: with a
  project id (a UUID) as `project_id`, otherwise with the user's words as
  `search` — `search` matches names, never ids. It carries that project's goals,
  progress and task counts and opens its full dashboard. Do not follow it with
  `get_dashboard_stats` or `get_recent_activity` for the same project. If
  `search` matches several projects, ask which one, then call it again with
  that `project_id`.
- **The user asked about spend, tokens or a period** → with a project id, call
  `get_dashboard_stats` with it directly; with a name, resolve it with
  `list_projects` (it opens nothing) first. Either way pass the period, once —
  instead of the overview, not after it.
- Only if something looks stalled or the user asks: `get_goal` on that goal,
  then `get_planning_ladder` (a ladder goal). `tasks_total` tells you which — a
  number means ladder, `null` means legacy, whose plans `list_plans` reads. Report
  a legacy goal as legacy rather than as empty.

If a list comes back `result_too_large`, narrow it — a smaller `limit`, an
`organization_id`, or `get_activity_summary` instead of the full log. Do not
retry it unchanged.

## Report

Answer in text from the result, whether or not a panel opened — some hosts
render none. Lead with what needs a human: the pending actions, grouped by kind,
each with its project. Then what happened recently. Then progress.

- State a dollar figure only from a `get_dashboard_stats` result you received,
  and verbatim. Never derive one from token counts — they are not the same
  number — and never estimate one. If spend was not asked for, leave it out.
- A pending action carries the identifier needed to act on it. **Never answer a
  decision or approve a gate without an explicit instruction from the user** —
  this command is read-only.
- Where a response leaves `can_cancel` as `null`, it was not computed. Do not
  present it as false.
- If a call was refused, say which, and give the cause if the message names one.
  Otherwise say the reason is not disclosed. Do not invent one.

Keep it to what fits on a screen. Offer to go deeper rather than pre-empting.
