# Common workflows

Sequences that answer real questions, so you stop hunting through the catalog for the next call.

Every id is a **UUID string**. Nothing accepts a name where an id is expected.
Only projects can be searched by name (the `search` argument of
`get_dashboard_overview` and `list_projects`); resolve any other name to an id
by listing and matching.

---

## Orient yourself

You almost never start with an id in hand.

1. `list_organizations` — the organizations the caller belongs to.
2. `get_dashboard_overview` with a `limit` — the caller's projects **with their
   goals already embedded**, each carrying status, progress and task counts.

That second call is usually the whole answer to "what am I working on?". For
"what needs me?", call `get_status` instead: pending actions and recent activity
across every project, in one call. Reach
for `list_projects` + `list_goals` per project only when you need filters the
overview does not take.

## Check on a project

One call per question — in a host that renders views, each of the first two
opens the project dashboard, and calling both shows it twice.

- `get_dashboard_overview` with `search` or `project_id` — the project's state:
  its goals, progress and task counts, and the whole dashboard with statistics,
  recent activity and proposed decisions.
- `get_dashboard_stats` — goals, runs, jobs and stages by status, artifact
  counts, active jobs, and token and spend totals for a window. The call when
  the question is spend, tokens or a period; resolve a named project with
  `list_projects` first. Instead of the overview, not after it.
- `get_recent_activity` — agent job events and activity-log entries merged,
  newest first, when the question is the activity itself.
- `get_activity_summary` — counts by category and priority, when you want shape
  rather than events.
- `list_project_activity` — the full log, paginated, when you need detail.

## Follow one goal

1. `get_goal` — full detail including the requirements document.
2. Branch on the goal's shape (see `domain-model.md`):
   - `tasks_total` is a number → `get_planning_ladder` for the whole tree in one
     call, or `get_goal_task_breakdown` for the flat task list.
   - `tasks_total` is `null` → `list_plans`, then `get_plan` and
     `get_plan_work_items`.

**Report `total_usage_usd` verbatim.** It is the goal's all-time spend. Never
derive a dollar figure from token counts.

`can_cancel` is computed for the caller on `list_goals` and `get_goal`. Where a
response leaves it `null`, that means not computed, not false.

## Start work

**From a written statement** — `create_goal`. What to expect:

- It takes **minutes**: a requirements agent writes the goal up before anything
  is persisted. A slow call is not a failed one, and firing a second while the
  first is in flight is the way to make a mess.
- **One call may create several goals.** The agent decides whether the scope is
  one objective or many.
- A retry with the **same text** is safe — creation is deduplicated on
  `(project_id, requirements_input)`. Change a single character and you get new
  goals alongside the old ones.
- If the response sets `cap_collapsed`, report `cap_collapse_message` verbatim
  rather than presenting the result as the full split.
- The goals are **Drafts**: saved, not planned. Never tell the user a Draft is
  being planned. Pass `auto_plan: true` only when the user asked for planning to
  start now; a same-text retry returns the existing goals unchanged, so to plan
  those use `mark_goal_ready`.

**Then** `mark_goal_ready` moves a Draft to review by the project's architects
(`PLANNING`) and starts its planner. Only a live Draft can be marked; anything
else is a `conflict`, so after a conflict read the goal with `get_goal` before
treating it as done.

**Once the plan is approved,** `execute_goal` flips an approved, parked ladder run from `READY` to
`ACTIVE` and starts AI work **whose usage is billed**. It is refused if the
project has not been started, the goal is deleted, or the run is not `READY` —
and those three are indistinguishable from the outcome alone, so read
`capability_execution.status` first. The first successful call is **not
reversible**: it stamps the start time and permanently removes the goal's delete
affordance. A `conflict` means this call started nothing, not that the run is
going, so read the goal before saying which.

## Edit a goal or rename a project

`update_goal_content` changes a goal's title, description or requirements
document; send only the fields to change. It does not change status
(`update_goal_status` does) and cannot edit a deleted goal. `rename_project`
renames a project; the name is cleaned the way the web app cleans it, and only
the project's client side may rename it. Both say so when they refuse: never
tell the user a change was made unless the call succeeded.

## A gate waiting on approval

`get_status` lists plans and review gates awaiting approval, and
`get_planning_ladder` shows where one sits in the goal. They are approved in the web
app, so tell the user that is where to go.

## Review what was delivered

- `list_deliverables` — what the project has delivered. A client-only viewer gets
  approved work alone; an architect also gets other statuses.
- `get_artifact` for detail, `get_artifact_content` for the body. It reads text
  only, so a binary file is in the web app.
- An architect sends a deliverable for approval, which shows up as a proposed
  decision linked to the artifact. Answer it with `respond_to_decision`.

## Triage the inbox

`get_inbox_unread_count` → `list_inbox_items` → `get_inbox_item` for detail →
`mark_inbox_item_read`.

## Work the decisions ledger

1. `list_project_decisions` — filter `status="proposed"` for what is awaiting an
   answer. Each entry carries the question behind it and its response trail.
2. `get_decision` — the full statement, origin and every response.
3. `respond_to_decision` — `approve` or `reject`, **on the caller's own
   behalf**. Never call this without an explicit instruction from the user: it
   records *them* as having decided. A decision already answered is refused
   rather than absorbed.

`update_decision` amends or revokes a decision's statement and is destructive —
it is not how you answer one.

## Administer an organization

Reads: `list_organization_members`, `get_organization_member`,
`list_member_project_access`, `list_organization_invites`, `list_project_members`.

Writes, all under `aipods:organization:write`, all needing confirmation:

- `invite_organization_member` ⚠ **sends an email.** An address on the deployment's
  access blocklist gets a success and no email, and an invitation's `message` is
  not part of the email.
- `resend_organization_invite` ⚠ **sends another email.**
- `revoke_organization_invite`, `remove_organization_member` — destructive.
- `set_organization_member_roles` — destructive because the route is a
  **whole-set replacement**: naming one role removes every other the member
  held. Read the member first and send the full intended set.
- `set_organization_member_status` — suspend or restore.

## Report on spend

- `get_organization_usage` — totals for a period (`today`, `last_week`,
  `last_30_days`).
- `get_organization_usage_by_project` — where it went.
- `get_organization_daily_usage` — per UTC day.
- `get_organization_seat_usage` — seats used against the tier cap. Gated on
  OWNER/ADMIN upstream, so a plain member gets `denied` with no explanation.
- `get_token_usage_daily` — per-project, per-day token buckets.

---

## Staying inside the limits

A result over **120 KiB** fails with `result_too_large` — the call is lost, not
truncated. Narrow it rather than retrying:

- Most list tools default to `limit` 50 and cap at 200. Ask for less.
- Filter first: `status`, `kind`, `category`, `audience`, `since`.
- Count before listing where a counting tool exists — `get_inbox_unread_count`,
  `get_activity_summary`.
- Prefer a batched read over a fan-out: `get_planning_ladder` returns the whole
  tree in one call, `get_dashboard_overview` embeds goals in projects, and
  `get_goal_context` returns the goal and its project together.

And when a write returns `dependency_error`, treat it as **ambiguous, not
failed**: it may have landed. A `conflict` means this call changed nothing, but
after an earlier attempt it may be that attempt which landed. Unless the tool's
own description says what the outcome means for it, re-read the resource and
decide from its actual state. No tool carries an idempotency key, so nothing is
replayed for you.
