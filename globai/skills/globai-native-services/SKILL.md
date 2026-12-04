---
name: globai-native-services
description: Work with AI Pods on Glob.AI — the platform where AI Pods execute goals for a project. Use when the user asks about their projects and goals and how they are progressing; about deliverables awaiting their approval; about the project decisions ledger, the inbox, activity or recent events; about their organization's members, invitations, roles, seats, token usage or spend; or when they want to create or edit a goal, start approved work, or answer a decision. Routes a request to the right tool and says what each needs, what it costs and what it cannot undo.
---


# Glob.AI

Glob.AI is where **AI Pods** carry out **goals** for a **project**. This skill routes a request to
the right tool and tells you what that tool needs before you call it.

The tools arrive over MCP as `globai`. If none are present, the connection is not
set up: read `globai-connection` or run this plugin's `connect` command, and do
not guess at answers you cannot look up.

This plugin connects to **53 tools** gated by 6 scopes, of which 16 write and **16 are destructive**.

## Start here

You will rarely have an id. Every id is a **UUID string**. Two tools —
`get_dashboard_overview` and `list_projects` — take a `search` argument that
filters projects by name; nothing else does, so for goals, artifacts, decisions
and everything else you resolve a name by listing and matching yourself.

- **"What needs me?" / "What is going on?"** → `get_status`. Pending actions
  and recent activity across every project the caller can read, in one call.
- **"What am I working on?"** → `get_dashboard_overview` with a `limit`. It
  returns the caller's projects with their goals already embedded — status,
  progress, task counts. It is usually the whole answer; do not fan out until it
  is not.
- **"How is project X doing?"** → `get_dashboard_overview` with `search`, once.
- **"Which organizations?"** → `list_organizations`.

**One call per question.** Several reads open a panel in hosts that render
views, one per call. `get_dashboard_overview` and `get_dashboard_stats` open the
same project dashboard: call the overview for a project's state, or — when the
question is spend, tokens or a period — `list_projects` to resolve the name and
then the statistics read, never both. The dashboard already shows recent
activity, so `get_recent_activity` is for questions about the activity itself.

## Routing

| The user wants… | Call |
| --- | --- |
| What needs them, across projects | `get_status` |
| Their projects and goals at a glance | `get_dashboard_overview` (pass `limit`) |
| One project's state | `get_dashboard_overview` with `search` or `project_id` |
| A project's spend, tokens or a period's counts | `list_projects` → `get_dashboard_stats` (instead of the overview) |
| What just happened in one project | `get_recent_activity`, then `list_project_activity` for detail |
| Shape of the activity log | `get_activity_summary` |
| Per-day token usage | `get_token_usage_daily` |
| One project | `get_project`; its people, `list_project_members` |
| Goals of a project | `list_goals`; one goal, `get_goal` |
| A goal **and** its project together | `get_goal_context` (one call, not two) |
| A ladder goal's tasks | `get_goal_task_breakdown` |
| A ladder goal's whole tree | `get_planning_ladder` (one call, not a stage walk) |
| A legacy goal's plans | `list_plans` → `get_plan` → `get_plan_work_items` |
| Plan text | `get_plan_content` |
| What the project has delivered | `list_deliverables` |
| An artifact's body | `get_artifact_content`; `get_artifact` returns its details with the content inline |
| Decisions awaiting an answer | `list_project_decisions` with `status="proposed"` |
| One decision in full | `get_decision` |
| Notifications | `get_inbox_unread_count` → `list_inbox_items` → `get_inbox_item` |
| Who is in an organization | `list_organization_members`, `get_organization_member` |
| Outstanding invitations | `list_organization_invites` |
| What one member can reach | `list_member_project_access` |
| Spend and seats | `get_organization_usage`, `get_organization_usage_by_project`, `get_organization_daily_usage`, `get_organization_seat_usage` |
| The pods on a project | `list_project_aipods` |
| To create a goal from a written statement | `create_goal` — **takes minutes**; the goals are Drafts |
| To start planning a Draft goal | `mark_goal_ready` |
| To edit a goal's title, description or requirements | `update_goal_content` |
| To rename a project | `rename_project` — client side only |
| To start an approved ladder run | `execute_goal` — ⚠ starts billed work |
| To answer a proposed decision | `respond_to_decision` — only when told to |
| To invite or manage members | `invite_organization_member`, `set_organization_member_roles`, … ⚠ |

`references/tool-catalog.md` has every tool with full argument tables. Open it
when the table above does not settle the call, or before passing an argument you
have not passed before.

Some work happens elsewhere: approving a plan or review gate, creating a project
and downloading a delivered file all belong to the web app, and an architect
sends a deliverable for approval. Say so rather than looking for a tool.

## Three pairs that get confused

**A goal is one of two kinds, and the tools do not overlap.** `tasks_total` is a
number on a planning-ladder goal and `null` on a legacy one. `get_goal_task_breakdown`
answers `not_found` on a legacy goal — that means "wrong model", not "no tasks", so
switch to `list_plans`, do not report the goal as empty.

**Stage gates vs the decisions ledger.** A stage gate is a *step of a ladder*
awaiting approval, and it is approved in the web app. `respond_to_decision`
answers a *recorded project decision*. Different objects, one shared word.

**`respond_to_decision` vs `update_decision`.** The first answers a decision; the
second amends or revokes its statement and is destructive.

## Before you write

The figures for this plugin's tools are in the summary at the top of this page.
**The destructive ones** are flagged so the host asks before each call. Most
have an effect you cannot take back by calling again: they discard or overwrite
state, email someone outside the workspace, record a final answer, or start AI
work that is billed to the project. A few, such as renaming a project, are
flagged because every write the listed view serves is. Confirm with the user
first, and name what will happen.

4 tools **send email or start work**:

- `create_goal` — Emails the project's architects once for each goal it creates.
- `execute_goal` — Starts AI work whose usage is billed.
- `invite_organization_member` — Sends an email to the address given.
- `resend_organization_invite` — Sends another email to the original address, with a new link: the links in earlier emails stop working.

Three deserve care for reasons the flags understate:

- `create_goal` takes **minutes** and may create **several** goals. A same-text
  retry is deduplicated and safe; a one-character change makes new goals. They
  are **Drafts** until `mark_goal_ready`; never say a Draft is being planned.
- `execute_goal`'s first success is **irreversible** — it stamps the start time
  and permanently removes the goal's delete affordance.
- `set_organization_member_roles` is a **whole-set replacement**: naming one role
  removes every other the member held. Read the member first.

`references/side-effects.md` lists every write with its flags.

## When a call fails

**The upstream error body is never forwarded.** You get one of these six outcomes
and a fixed sentence. The sentence names an invalid argument's field, or the cause
where it is on a fixed list, such as no free seat. Anything else comes back with
no reason, so do not invent one.

| Outcome | What to do |
| --- | --- |
| `invalid_arguments` | Rejected by validation, here or by the service; nothing changed. Fix the arguments, or meet the state the tool's description asks for. |
| `not_found` | Does not exist **or is not visible to this user**. Do not retry. |
| `conflict` | Disagrees with current state. Re-read, then decide. |
| `denied` | Refused for this principal, or the tool is off this profile. Do not retry. |
| `result_too_large` | Over 120 KiB. Narrow it — smaller `limit`, a filter, or a counting tool. |
| `dependency_error` | Try once, then report it as a platform problem. |

A **403** with `insufficient_scope` is different: it is real, and it names the
scope to request. See `globai-connection`.

A write that returns `dependency_error` is **ambiguous, not failed**: it may
have landed. A `conflict` means this call changed nothing, but after an earlier
attempt it may be that attempt which landed. Unless the tool's own description
says what the outcome means for it, re-read the item before calling again.
Nothing is automatically replayed.

## Arguments

- Ids are UUID strings. Resolve names by listing first.
- Lists default to `limit` 50 and mostly cap at 200. `offset` pages.
- `total_usage_usd` is the authoritative spend. **Report it verbatim; never
  derive dollars from token counts.**
- `can_cancel` is computed for the caller on `list_goals` and `get_goal`. Where a
  response leaves it `null`, that means not computed, not false.
  `allowed_transitions` describes the state machine, not this
  user's permission: it can rule a move out, never in.

## Reference

- `references/domain-model.md` — how organizations, projects, pods, goals,
  ladders, plans and artifacts fit together. **Read this first if a tool
  choice feels ambiguous.**
- `references/workflows.md` — sequences for orienting, following a goal, gating,
  delivering, triage, org admin and spend.
- `references/tool-catalog.md` — all 53 tools, arguments and constraints.
- `references/side-effects.md` — every write, its flags, and the failure table.
- `references/scopes-and-profiles.md` — what a sign-in permits.
