# Glob.AI tool catalog

All 53 tools this plugin connects to, projected from the server's own registry.

Tool descriptions are quoted **verbatim** from the server, so this page cannot disagree with the tool descriptions a client actually receives.

`destructive` means the host asks before the call. It marks an effect you cannot take back by calling again (discarding or overwriting state, sending an email, recording a final answer, starting billed AI work) and every write the listed view serves. `idempotent` means a second identical call leaves the state the first one produced — it is not a retry licence, since no tool accepts an idempotency key.

## Index

| Tool | Scope | Writes |
| --- | --- | --- |
| [`create_goal`](#create_goal) | `aipods:execute` | **destructive** ⚠ |
| [`execute_goal`](#execute_goal) | `aipods:execute` | **destructive** ⚠ |
| [`get_activity_summary`](#get_activity_summary) | `aipods:read` | — |
| [`get_artifact`](#get_artifact) | `aipods:read` | — |
| [`get_artifact_content`](#get_artifact_content) | `aipods:read` | — |
| [`get_dashboard_overview`](#get_dashboard_overview) | `aipods:read` | — |
| [`get_dashboard_stats`](#get_dashboard_stats) | `aipods:read` | — |
| [`get_decision`](#get_decision) | `aipods:read` | — |
| [`get_goal`](#get_goal) | `aipods:read` | — |
| [`get_goal_context`](#get_goal_context) | `aipods:read` | — |
| [`get_goal_task_breakdown`](#get_goal_task_breakdown) | `aipods:read` | — |
| [`get_inbox_item`](#get_inbox_item) | `aipods:inbox` | — |
| [`get_inbox_unread_count`](#get_inbox_unread_count) | `aipods:inbox` | — |
| [`get_organization_daily_usage`](#get_organization_daily_usage) | `aipods:read` | — |
| [`get_organization_member`](#get_organization_member) | `aipods:read` | — |
| [`get_organization_seat_usage`](#get_organization_seat_usage) | `aipods:read` | — |
| [`get_organization_usage`](#get_organization_usage) | `aipods:read` | — |
| [`get_organization_usage_by_project`](#get_organization_usage_by_project) | `aipods:read` | — |
| [`get_plan`](#get_plan) | `aipods:read` | — |
| [`get_plan_content`](#get_plan_content) | `aipods:read` | — |
| [`get_plan_work_items`](#get_plan_work_items) | `aipods:read` | — |
| [`get_planning_ladder`](#get_planning_ladder) | `aipods:read` | — |
| [`get_project`](#get_project) | `aipods:read` | — |
| [`get_recent_activity`](#get_recent_activity) | `aipods:read` | — |
| [`get_status`](#get_status) | `aipods:read` | — |
| [`get_token_usage_daily`](#get_token_usage_daily) | `aipods:read` | — |
| [`invite_organization_member`](#invite_organization_member) | `aipods:organization:write` | **destructive** ⚠ |
| [`list_deliverables`](#list_deliverables) | `aipods:read` | — |
| [`list_goals`](#list_goals) | `aipods:read` | — |
| [`list_inbox_items`](#list_inbox_items) | `aipods:inbox` | — |
| [`list_member_project_access`](#list_member_project_access) | `aipods:read` | — |
| [`list_organization_invites`](#list_organization_invites) | `aipods:read` | — |
| [`list_organization_members`](#list_organization_members) | `aipods:read` | — |
| [`list_organizations`](#list_organizations) | `aipods:read` | — |
| [`list_plans`](#list_plans) | `aipods:read` | — |
| [`list_project_activity`](#list_project_activity) | `aipods:read` | — |
| [`list_project_aipods`](#list_project_aipods) | `aipods:read` | — |
| [`list_project_decisions`](#list_project_decisions) | `aipods:read` | — |
| [`list_project_members`](#list_project_members) | `aipods:read` | — |
| [`list_projects`](#list_projects) | `aipods:read` | — |
| [`mark_goal_ready`](#mark_goal_ready) | `aipods:execute` | **destructive** |
| [`mark_inbox_item_read`](#mark_inbox_item_read) | `aipods:inbox` | **destructive** |
| [`propose_decision`](#propose_decision) | `aipods:decisions:write` | **destructive** |
| [`remove_organization_member`](#remove_organization_member) | `aipods:organization:write` | **destructive** |
| [`rename_project`](#rename_project) | `aipods:execute` | **destructive** |
| [`resend_organization_invite`](#resend_organization_invite) | `aipods:organization:write` | **destructive** ⚠ |
| [`respond_to_decision`](#respond_to_decision) | `aipods:decisions:respond` | **destructive** |
| [`revoke_organization_invite`](#revoke_organization_invite) | `aipods:organization:write` | **destructive** |
| [`set_organization_member_roles`](#set_organization_member_roles) | `aipods:organization:write` | **destructive** |
| [`set_organization_member_status`](#set_organization_member_status) | `aipods:organization:write` | **destructive** |
| [`update_decision`](#update_decision) | `aipods:decisions:write` | **destructive** |
| [`update_goal_content`](#update_goal_content) | `aipods:execute` | **destructive** |
| [`update_goal_status`](#update_goal_status) | `aipods:execute` | **destructive** |

⚠ sends email or starts work — see each entry.

## Tools

### `create_goal`

*Create goals from requirements*

**Scope** `aipods:execute` · **Writes** destructive=true, idempotent=true, open-world=false · **Timeout** 210s

> ⚠ **Sends email or starts work:** Emails the project's architects once for each goal it creates.

Create goals on a project from a requirements statement, written up by the platform's requirements agent.

**One call may create several goals.** The agent reads ``requirements_input``, decides whether the scope is one objective or several, and the response carries every goal it created. It writes the goals up before saving them, so a legitimate call takes minutes, and a slow call has not failed.

A retry with the **same text** is safe: creation is deduplicated on the project and the input, so re-sending after a timeout returns the goals the first call created rather than making them twice. The exception: when the split itself fails on a project's first goal while the project is still ``PENDING``, a fallback goal is saved with its own reference, so a retry can add a second one, and ``list_goals`` shows what exists. Anywhere else a failed split is refused and saves nothing. A changed text — however slightly — creates new goals alongside the old ones.

When the agent's split exceeds the per-call cap, the response keeps the top goals and sets ``cap_collapsed: true`` with a ``cap_collapse_message`` saying what was folded together, so the result is not the full split.

**New goals are Drafts by default.** A Draft is saved but not planned: planning starts when someone marks it ready (``mark_goal_ready``, or Mark as ready on the Goals page). ``auto_plan: true`` starts planning at creation, except on a project whose plans come from an external tool, where the goals wait as Drafts for that plan. A same-text retry returns the existing goals as they are, so planning those takes ``mark_goal_ready``.

Each goal created emails the project's architects, once per goal.

This is the direct path from a written statement. Requirements can also be shaped in conversation first, in the Glob.AI web app, whose assistant creates the goals once the scope is agreed.

**Arguments**

- `project_id` — UUID of the project.
- `requirements_input` — What to achieve, in any format (1-5000 characters).
- `entry_point` — Always ``chat``; present so an oversized split is collapsed with a warning rather than refused.
- `auto_plan` — Start planning at creation (default false: the goals are Drafts).

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `project_id` | string | yes |  | — |
| `requirements_input` | string | yes |  | min_length=1, max_length=5000 |
| `entry_point` | string — `chat` | no | `'chat'` | — |
| `auto_plan` | boolean | no | `False` | — |

**Returns** `object` — `CreateGoalResponse`

### `execute_goal`

*Start a goal's execution*

**Scope** `aipods:execute` · **Writes** destructive=true, idempotent=false, open-world=false

> ⚠ **Sends email or starts work:** Starts AI work whose usage is billed.

Start a goal's READY run, once its kickoff gate is approved.

Approving the kickoff gate leaves the goal's run READY WITHOUT starting it — progression is deferred. This is the explicit trigger that flips READY -> ACTIVE and runs the deferred progression, which activates the next stage (e.g. the first ORCHESTRATION stage, spawning its child). **The work it starts is billable usage.**

**Several separate conflicts, and the outcome alone does not tell some of them apart.** The project must be running — a project that has not been started refuses every goal on it, and starting the project is a separate action. The goal must not be deleted; a deleted goal must be restored first. And the run itself must be ``READY``: a run that is already going, or one whose kickoff gate has not been approved, is refused. ``capability_execution.status`` on the goal shows the run's state. Four more refusals name their cause in the message: execution capacity still being set up, a subscription that does not allow running work, the organization's platform migration in progress, and a goal whose progress is reported by an external tool, which this call never starts.

**The first successful call is not reversible.** It stamps the goal's start time, which is never overwritten and which permanently removes the goal's delete affordance, and it spawns real work. A later call starts no second run: it is answered as already running or refused. A conflict means this call started nothing, not that the run is going. A failure with no clear answer can come after the run has started, so read the status before trying again.

**Arguments**

- `goal_id` — UUID of the goal whose READY run to start.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `goal_id` | string | yes |  | — |

**Returns** `object` — `dict`

### `get_activity_summary`

*Summarize project activity*

**Scope** `aipods:read` · **Read-only**

Get counts of a project's activity log grouped by category and priority.

**Arguments**

- `project_id` — UUID of the project.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `project_id` | string | yes |  | — |

**Returns** `object` — `ActivitySummaryResponse`

### `get_artifact`

*Get an artifact*

**Scope** `aipods:read` · **Read-only**

Get full details of an artifact including its inline content.

**Arguments**

- `artifact_id` — UUID of the artifact.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `artifact_id` | string | yes |  | — |

**Returns** `object` — `ArtifactResponse`

### `get_artifact_content`

*Download artifact content*

**Scope** `aipods:read` · **Read-only**

Download artifact content. Returns inline content or object storage content.

Only works for text-based artifacts (markdown, plain text). A binary
artifact, such as a delivered PDF, cannot be retrieved through this
server: the call fails with a general service error, and the file
itself is in the web app.

**Arguments**

- `artifact_id` — UUID of the artifact.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `artifact_id` | string | yes |  | — |

**Returns** `text` — `text/markdown (no response model)`

### `get_dashboard_overview`

*Open a project or portfolio dashboard*

**Scope** `aipods:read` · **Read-only**

Open one project's dashboard, or the caller's portfolio of projects, with each project's goals embedded — status, progress percentage and task counts per goal.

One question about a project's state is one call. With the project's name as ``search``, or its identifier as ``project_id``, this opens that project's dashboard. The result carries the project and its goals, and the panel reads its statistics, spend, recent activity and proposed decisions, so it already shows what ``get_dashboard_stats`` and ``get_recent_activity`` report. Each extra call opens another panel. If ``search`` matches more than one project, call this again with the right ``project_id`` from the result.

With neither ``search`` nor ``project_id`` it opens the portfolio: the caller's projects grouped by organization. On that path pass ``limit`` (at most 20) — an unpaged overview carries every project's goals and can exceed the result ceiling.

**Arguments**

- `search` — Case-insensitive substring match on the project name.
- `project_id` — UUID of one project; returns that project alone, and is refused when the caller cannot read it.
- `organization_id` — Scope the result to one organization.
- `role` — Keep only projects where the caller holds this role (``ARCHITECT`` or ``CLIENT``).
- `status` — Filter projects by status.
- `limit` — Results per page (1-200); at most 20 for the portfolio.
- `offset` — Pagination offset.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `limit` | integer | no | `None` | ge=1, le=200 |
| `offset` | integer | no | `None` | ge=0 |
| `organization_id` | string | no | `None` | — |
| `project_id` | string | no | `None` | — |
| `role` | string | no | `None` | — |
| `search` | string | no | `None` | — |
| `status` | string | no | `None` | — |

**Returns** `object` — `DashboardOverviewResponse`

### `get_dashboard_stats`

*Get project statistics*

**Scope** `aipods:read` · **Read-only**

Get aggregate execution statistics for one project — goals, runs, jobs and stages by status, artifact counts, active jobs, and token and spend totals for the requested window — shown on the project's dashboard.

This is the call when the caller asks about spend, token use or a reporting window. For a project's state in general, call ``get_dashboard_overview`` instead; it opens the same dashboard, and each call opens another panel.

It takes a ``project_id``. If the caller named the project, resolve the name with ``list_projects`` first — it opens no panel — and then call this once.

Spend and token totals are reported by the service; these figures carry no rate, so a dollar figure cannot be worked out from token counts.

**Arguments**

- `project_id` — UUID of the project.
- `period` — Window to report over — ``all`` (default), ``current_cycle``, ``last_3_months``, ``last_6_months``, or ``custom``.
- `from_date` — Inclusive UTC start day (``YYYY-MM-DD``); only with ``period=custom``.
- `to_date` — Inclusive UTC end day (``YYYY-MM-DD``); only with ``period=custom``.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `project_id` | string | yes |  | — |
| `period` | string | no | `None` | — |
| `from_date` | string (ISO-8601 date) | no | `None` | — |
| `to_date` | string (ISO-8601 date) | no | `None` | — |

**Returns** `object` — `DashboardStatsResponse`

### `get_decision`

*Get a decision*

**Scope** `aipods:read` · **Read-only**

Get one decision in full: its statement, the question or message it came from, its status, and every response recorded against it.

Use this once a specific ``decision_id`` is known; ``list_project_decisions`` is how to find one.

Answers ``not_found`` when the deployment has project decisions turned off, or when the decision belongs to a different project.

**Arguments**

- `project_id` — UUID of the project the decision belongs to.
- `decision_id` — UUID of the decision.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `project_id` | string | yes |  | — |
| `decision_id` | string | yes |  | — |

**Returns** `object` — `DecisionResponse`

### `get_goal`

*Get a goal*

**Scope** `aipods:read` · **Read-only**

Get full details of a goal including its requirements_document.

**Arguments**

- `goal_id` — UUID of the goal.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `goal_id` | string | yes |  | — |

**Returns** `object` — `GoalResponse`

### `get_goal_context`

*Get a goal's planning context*

**Scope** `aipods:read` · **Read-only**

Read a goal together with the project it belongs to, in one call.

Returns the goal payload, including the ``requirements_document`` written when the goal was defined, and the project the goal belongs to. Use it to see a goal in its project's context.

**Arguments**

- `goal_id` — UUID of the goal.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `goal_id` | string | yes |  | — |

**Returns** `object` — `{goal: GoalResponse, project: ProjectResponse | null}`

### `get_goal_task_breakdown`

*Get a goal's task breakdown*

**Scope** `aipods:read` · **Read-only**

Get a goal's flattened leaf-task list with its authoritative task counts.

This is the task list for a **planning-ladder goal**, and the only one reachable here: its tasks are the ladder's leaf stages, not work items, and no other tool in this profile can enumerate them. ``tasks_total``/``tasks_done`` are the same figures ``get_goal`` reports, so the list never disagrees with the goal.

Answers ``not_found`` for a **legacy goal** or one not yet planned, which have no ladder — for a legacy goal, read its plans with ``list_plans`` and take the work items from ``get_plan`` instead. Check the goal's ``tasks_total`` first: a number means this tool answers, ``null`` means the goal has no ladder.

Each leaf carries ``stage_exec_id``, which is a real stage execution id **only for a leaf that has spawned**. A leaf the composition predicts but has not yet created carries a synthetic ``planned:<spawning stage execution id>:<stage definition id>`` string instead: unique and stable, so it is safe as a list key, and not a stage execution id.

**Arguments**

- `goal_id` — UUID of the goal.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `goal_id` | string | yes |  | — |

**Returns** `object` — `GoalTaskBreakdownResponse`

### `get_inbox_item`

*Get an inbox item*

**Scope** `aipods:inbox` · **Read-only**

Get full details of an inbox item including its payload.

Reading an item does not mark it read; call ``mark_inbox_item_read`` for that.

**Arguments**

- `inbox_item_id` — UUID of the inbox item.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `inbox_item_id` | string | yes |  | — |

**Returns** `object` — `InboxItemResponse`

### `get_inbox_unread_count`

*Count unread inbox items*

**Scope** `aipods:inbox` · **Read-only**

Get the count of unread inbox items for a project.

**Arguments**

- `project_id` — UUID of the project.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `project_id` | string | yes |  | — |

**Returns** `object` — `UnreadCountResponse`

### `get_organization_daily_usage`

*Get daily organization usage*

**Scope** `aipods:read` · **Read-only**

Break an organization's usage down by day — requests, failed requests and tokens per UTC day.

The time dimension under ``get_organization_usage``, and the tool for "when did that spike happen?" or "are we using more than last week?". Every day inside the period is present, with zeros for quiet days, so there are no gaps to fill in.

``total_requests_with_error`` counts requests that failed. A day where it approaches ``total_requests`` is worth mentioning: the work was paid for and did not land. An organization reporting from its usage ledger does not record failures, so this stays 0 there.

``provisioning_status: not_provisioned`` means unmeasured rather than zero.

**Owners, admins and billing members only.** Anyone else is refused with ``denied``, and a retry gets the same answer.

**Arguments**

- `organization_id` — UUID of the organization.
- `period` — ``today``, ``last_week`` or ``last_30_days``. Defaults to ``last_30_days`` — there is no server-side default, so a window is always sent.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `organization_id` | string | yes |  | — |
| `period` | string — `today` \| `last_week` \| `last_30_days` | no | `'last_30_days'` | — |

**Returns** `object` — `OrgUsageDailyResponse`

### `get_organization_member`

*Get an organization member*

**Scope** `aipods:read` · **Read-only**

Read one person's membership in an organization — their roles, their status, when they joined and when they were last seen.

The single-record counterpart to ``list_organization_members``, and the tool to reach for once you know *who* you are asking about. Use the listing to find the ``user_id``.

Carries the same fields a roster row does, including ``last_active`` (null when they have never signed in, which is a different answer from a recent date) and ``project_count``, the number of projects in this organization where they hold active access. There is no name field: a member is identified by their address.

Any member of the organization may call this. A non-member is refused with ``denied``.

**Arguments**

- `organization_id` — UUID of the organization.
- `user_id` — UUID of the member, from ``list_organization_members``.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `organization_id` | string | yes |  | — |
| `user_id` | string | yes |  | — |

**Returns** `object` — `MembershipResponse`

### `get_organization_seat_usage`

*Get organization seat usage*

**Scope** `aipods:read` · **Read-only**

Read how many member seats an organization has used against its tier cap.

Answers "can we add anyone else?" and "how many seats are left?". Both active members and unexpired pending invitations count against the cap, so a team cannot claim seats by sending invitations it never fills.

**Administrators only.** An ordinary member is refused with ``denied`` every time. That refusal means "you are not an owner or admin of this organization", not that anything is wrong, and a retry gets the same answer.

``max_active_members`` is null when the tier has no cap or the organization has no live subscription. In that case there is no ratio, only the member count. ``subscription_admits_members`` is false while there is no live subscription, and every path that adds a member is then refused, whatever the count says.

This tool does not send invitations; ``invite_organization_member`` does, and a seat is consumed by an unexpired pending invitation as well as by an active member.

**Arguments**

- `organization_id` — UUID of the organization.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `organization_id` | string | yes |  | — |

**Returns** `object` — `OrgSeatUsageResponse`

### `get_organization_usage`

*Get organization usage*

**Scope** `aipods:read` · **Read-only**

Total an organization's model usage for a period — requests, tokens and cost.

The headline answer to "what have we used?" and "what is this costing us?". Use ``get_organization_usage_by_project`` to see where it went, and ``get_organization_daily_usage`` to see when.

**A ``provisioning_status`` of ``not_provisioned`` means the totals are unmeasured, not zero.** The organization has no usage reporting set up, so reporting "you have spent nothing" would be a confident wrong answer; say that usage is not being reported yet.

The result carries a ``methodology`` string saying where the figures came from. An organization on Glob.AI OS 2 reports from its usage ledger, and the invoice remains the billed figure, which this server does not expose.

**Owners, admins and billing members only.** Anyone else is refused with ``denied``, and a retry gets the same answer.

**Arguments**

- `organization_id` — UUID of the organization.
- `period` — ``today``, ``last_week`` or ``last_30_days``. Defaults to ``last_30_days`` — there is no server-side default, so a window is always sent.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `organization_id` | string | yes |  | — |
| `period` | string — `today` \| `last_week` \| `last_30_days` | no | `'last_30_days'` | — |

**Returns** `object` — `OrgUsageRollupResponse`

### `get_organization_usage_by_project`

*Get organization usage by project*

**Scope** `aipods:read` · **Read-only**

Break an organization's usage down by project — where the requests, tokens and cost went.

The drill-down under ``get_organization_usage``, and the tool for "which project is spending the most?".

Two things about the shape affect how the numbers read. **Only projects with activity in the period appear**: a project that exists and did nothing is absent rather than present with a zero. And an ``unmapped`` entry carries activity under a token that binds to no local project — admin-created tokens, tokens predating provisioning, deleted projects. Include it, or the rows will not sum to the total the rollup reports.

``provisioning_status: not_provisioned`` means unmeasured rather than zero, as it does on the rollup.

**Owners, admins and billing members only.** Anyone else is refused with ``denied``, and a retry gets the same answer.

**Arguments**

- `organization_id` — UUID of the organization.
- `period` — ``today``, ``last_week`` or ``last_30_days``. Defaults to ``last_30_days`` — there is no server-side default, so a window is always sent.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `organization_id` | string | yes |  | — |
| `period` | string — `today` \| `last_week` \| `last_30_days` | no | `'last_30_days'` | — |

**Returns** `object` — `OrgUsageByProjectResponse`

### `get_plan`

*Get a plan*

**Scope** `aipods:read` · **Read-only**

Get a plan with its work_items included.

**Arguments**

- `plan_id` — UUID of the plan.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `plan_id` | string | yes |  | — |

**Returns** `object` — `PlanResponse`

### `get_plan_content`

*Download plan content*

**Scope** `aipods:read` · **Read-only**

Download plan content (markdown) from object storage.

**Arguments**

- `plan_id` — UUID of the plan.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `plan_id` | string | yes |  | — |

**Returns** `text` — `text/markdown (no response model)`

### `get_plan_work_items`

*List a plan's work items*

**Scope** `aipods:read` · **Read-only**

Get work items for a plan with their dependency DAG (depends_on field).

**Arguments**

- `plan_id` — UUID of the plan.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `plan_id` | string | yes |  | — |

**Returns** `array` — `list`

### `get_planning_ladder`

*Get a goal's stages and plan*

**Scope** `aipods:read` · **Read-only**

Get a goal's whole plan of stages in one call: what runs, in what order, and where each stage stands.

Shows a goal's progress stage by stage, and lets an agent that drives or reports on the stages do it without one call per stage. Bundles three parts:

- ``capability_execution``: the goal's run, with its ``stage_executions`` summaries (live status and kind per stage).
- ``capability_definition``: the planned capability — its stages (kind, execution_mode, delegation_level, aipod, child_capability_slug) and transitions (the order to walk).
- ``capabilities``: a ``{slug: capability_definition}`` map of the catalog capabilities its orchestration stages delegate to.

**Arguments**

- `goal_id` — UUID of the goal.

Returns:
``{capability_execution, capability_definition, capabilities}`` on success. When the goal has no run or planned definition yet, this reports not found.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `goal_id` | string | yes |  | — |

**Returns** `object` — `CapabilityExecutionResponse`

### `get_project`

*Get a project*

**Scope** `aipods:read` · **Read-only**

Get full details of a single project.

The response includes ``organization_id`` and ``organization_name`` so
a project can be named under its organization (``Organization / Project``)
instead of by UUID.

**Arguments**

- `project_id` — UUID of the project.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `project_id` | string | yes |  | — |

**Returns** `object` — `ProjectResponse`

### `get_recent_activity`

*Get recent project activity*

**Scope** `aipods:read` · **Read-only**

Get the most recent events on one project, from its activity log, newest first.

A project's dashboard (``get_dashboard_overview``) already shows its recent activity. Use this when the caller asks about the activity itself, not for the project's state.

**Arguments**

- `project_id` — UUID of the project.
- `limit` — Events to return (1-200, default 50).

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `project_id` | string | yes |  | — |
| `limit` | integer | no | `50` | ge=1, le=200 |

**Returns** `object` — `DashboardRecentActivityResponse`

### `get_status`

*Get what needs your attention*

**Scope** `aipods:read` · **Read-only**

Get what needs the caller and what has happened, across every project they can read: pending actions first — decisions awaiting their answer, plans awaiting kickoff approval, review gates awaiting approval, deliverables awaiting review and failed goals — then recent activity, each tagged with its project and organization.

This is the call for "what needs me?" or "what is going on across my projects?". Call it once; it opens the status panel. For one project's state call ``get_dashboard_overview`` instead.

A decision, plan, gate or deliverable is listed only when the caller holds the permission to act on it; a failed goal is listed for anyone who can read the goal. Each pending action carries the identifier for it: ``decision_id`` for ``respond_to_decision``, ``stage_exec_id`` for a plan or review gate, which is approved where the caller's view offers it or in the web app.

**Arguments**

- `organization_id` — Only projects in this organization.
- `activity_limit` — Activity entries to return (1-100, default 20).
- `pending_limit` — Pending actions to return (1-200, default 50); the per-kind counts cover all of them.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `organization_id` | string | no | `None` | — |
| `activity_limit` | integer | no | `None` | ge=1, le=100 |
| `pending_limit` | integer | no | `None` | ge=1, le=200 |

**Returns** `object` — `DashboardStatusResponse`

### `get_token_usage_daily`

*Get a project's daily token usage*

**Scope** `aipods:read` · **Read-only**

Get per-day token usage for one project, as UTC calendar buckets.

**Arguments**

- `project_id` — UUID of the project.
- `days` — How many days back to report (1-90, default 14).
- `period` — Optional named window, as in ``get_dashboard_stats``.
- `from_date` — Inclusive UTC start day; only with ``period=custom``.
- `to_date` — Inclusive UTC end day; only with ``period=custom``.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `project_id` | string | yes |  | — |
| `days` | integer | no | `14` | ge=1, le=90 |
| `period` | string | no | `None` | — |
| `from_date` | string (ISO-8601 date) | no | `None` | — |
| `to_date` | string (ISO-8601 date) | no | `None` | — |

**Returns** `object` — `DashboardTokenUsageDailyResponse`

### `invite_organization_member`

*Invite someone to an organization*

**Scope** `aipods:organization:write` · **Writes** destructive=true, idempotent=false, open-world=true

> ⚠ **Sends email or starts work:** Sends an email to the address given.

Invite somebody to join an organization by email, in the roles they will hold once they accept.

**This sends mail to a real person and cannot be unsent**, so a typo in the address reaches a stranger. It is also the only way to add someone: no tool adds an existing user directly.

A success means the invitation was recorded, not that mail went out. Where the deployment enforces its access blocklist, a blocklisted address gets a ``PENDING`` invitation, a success response and no email, and nothing in the response says so.

A refusal is one of these. Denied: the caller is not an owner or admin. Conflict: the person is already a member, the address has a pending invitation, no seat is free, the organization has no active subscription, or an access rule conflicts with the address, and the message says which. Invalid arguments: a malformed address, or ``default_project_id`` belongs to another organization. Other causes come back without a reason: organizations are switched off on this deployment (every organization call then answers ``not_found``), or the address check is unavailable (the invitation is refused, and this is the only cause worth retrying later).

``roles`` takes only ``CONTRIBUTOR``, ``MEMBER`` and ``BILLING``. ``OWNER`` and ``ADMIN`` are granted in the console, not here.

``list_organization_invites`` shows the new invitation and yields the ``invite_id`` for resending or revoking.

**Arguments**

- `organization_id` — UUID of the organization.
- `email` — Address to invite. Reaches a real inbox — check it first.
- `roles` — Roles granted on acceptance, at least one, from ``CONTRIBUTOR``, ``MEMBER`` and ``BILLING``.
- `message` — Optional note kept on the invitation and returned by ``list_organization_invites`` (up to 2000 characters). The email does not include it.
- `default_project_id` — Optional landing project; must belong to this organization.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `organization_id` | string | yes |  | — |
| `email` | string | yes |  | — |
| `roles` | array[string] — `CONTRIBUTOR` \| `MEMBER` \| `BILLING` | yes |  | min_length=1 |
| `message` | string | no | `None` | max_length=2000 |
| `default_project_id` | string | no | `None` | — |

**Returns** `object` — `InviteResponse`

### `list_deliverables`

*List a project's deliverables*

**Scope** `aipods:read` · **Read-only**

List what a project has delivered to its client, newest first.

The answer to "what have we been given?", and the tool that finds a deliverable's ``artifact_id``. Architects can also list artifacts by run, by stage or by goal, or every artifact a project holds, internal kinds and unapproved work included.

Returns metadata, never file contents. ``get_artifact_content`` reads text only; a binary ``delivered-file`` cannot be retrieved through this server, and the file itself is in the web app.

What comes back depends on the caller's project role. A client-only viewer gets approved work and nothing else. An architect also gets client-audience artifacts in every other status, including drafts and retracted files, so that answer is wider than what the client can see. A credential limited to a single run or stage cannot call it.

A listing can write. On a project created from a requirements conversation, the first listing creates the artifact that summarizes that conversation when it does not exist yet.

**Arguments**

- `project_id` — UUID of the project.
- `audience` — Always ``client``; present so the audience reaches the server, not so it can be changed.
- `kind` — Keep only one client-facing kind — ``summary``, ``report``, ``readme``, ``requirements`` or ``delivered-file``.
- `limit` — Results per page (1-200, default 50).
- `offset` — Pagination offset (default 0).

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `project_id` | string | yes |  | — |
| `audience` | string — `client` | no | `'client'` | — |
| `kind` | string — `summary` \| `report` \| `readme` \| `requirements` \| `delivered-file` | no | `None` | — |
| `limit` | integer | no | `50` | ge=1, le=200 |
| `offset` | integer | no | `0` | ge=0 |

**Returns** `paginated` — `PaginatedResponse[ArtifactResponse]`

### `list_goals`

*List a project's goals*

**Scope** `aipods:read` · **Read-only**

List goals for a project.

Each item carries ``goal_id``, ``status``, ``goal_title``, ``progress_pct``, ``total_usage_usd`` and ``allowed_transitions``. ``total_usage_usd`` is the goal's all-time spend in USD, as the service reports it; these figures carry no rate, so a dollar figure cannot be worked out from token counts. ``can_cancel`` is computed per item against the caller's own roles. Fall back to ``get_goal`` when ``allowed_transitions`` is absent (older backends omit it).

**Arguments**

- `project_id` — UUID of the project.
- `status` — Optional filter — CREATED | PLANNING | IN_PROGRESS | COMPLETED | FAILED | CANCELLED.
- `limit` — Results per page (1-200, default 50).
- `offset` — Pagination offset (default 0).

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `limit` | integer | no | `50` | — |
| `offset` | integer | no | `0` | — |
| `project_id` | string | yes |  | — |
| `status` | string | no | `None` | — |

**Returns** `paginated` — `PaginatedResponse[GoalResponse]`

### `list_inbox_items`

*List inbox items*

**Scope** `aipods:inbox` · **Read-only**

List inbox items for a project.

**Arguments**

- `project_id` — UUID of the project.
- `status` — Optional filter — UNREAD | READ | DONE.
- `type` — Optional filter — task_started | task_completed | job_failed | approval_required | run_completed | etc.
- `limit` — Results per page (1-200, default 50).
- `offset` — Pagination offset (default 0).

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `limit` | integer | no | `50` | — |
| `offset` | integer | no | `0` | — |
| `project_id` | string | yes |  | — |
| `status` | string | no | `None` | — |
| `type` | string | no | `None` | — |

**Returns** `paginated` — `PaginatedResponse[InboxItemResponse]`

### `list_member_project_access`

*List a member's project access*

**Scope** `aipods:read` · **Read-only**

List the projects one member of an organization can reach, and the role they hold in each.

Answers "what does this person actually have access to?" — the question that matters before changing their roles or removing them, and the one a roster row's ``project_count`` only gives a number for.

**Administrators only.** An ordinary member of the organization is refused with ``denied`` every time. That refusal means "you are not an owner or admin here", not that anything is wrong, and a retry gets the same answer.

Returns only projects where the membership is active, so a project someone was removed from is absent rather than listed as revoked.

**Arguments**

- `organization_id` — UUID of the organization.
- `user_id` — UUID of the member, from ``list_organization_members``.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `organization_id` | string | yes |  | — |
| `user_id` | string | yes |  | — |

**Returns** `array` — `List[MemberProjectAccessResponse]`

### `list_organization_invites`

*List organization invitations*

**Scope** `aipods:read` · **Read-only**

List an organization's invitations — who has been asked to join, in what role, and what became of it.

The other half of "who has access?". ``list_organization_members`` shows people who accepted; this shows the ones who have not yet, and it is where the ``invite_id`` for resending or revoking comes from.

Each row carries the address, the roles the invitation grants on acceptance, its ``status``, ``expires_at``, and the timestamps that record its outcome — ``accepted_at``, ``declined_at``, ``revoked_at``. An invitation that has simply run out of time is distinguishable from one somebody turned down, and the two are worth reporting differently.

**Administrators only.** An ordinary member is refused with ``denied`` every time; that is the normal case, not an incident.

**Arguments**

- `organization_id` — UUID of the organization.
- `status` — Keep only invitations in this state — ``PENDING`` is usually the one worth asking for. Omit for every invitation the organization has ever issued.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `organization_id` | string | yes |  | — |
| `status` | string | no | `None` | — |

**Returns** `array` — `List[InviteResponse]`

### `list_organization_members`

*List organization members*

**Scope** `aipods:read` · **Read-only**

List the people who belong to an organization — roles, status, and when they were last seen.

The answer to "who is on my team?" and "who has not logged in?"; ``list_organizations`` yields the ``organization_id``. Each row carries email, roles, status, ``last_active`` (null when they have never signed in) and ``project_count`` (projects here where they hold active access). There is no name field — derive a display name from the address. Returns a plain array; the route does not paginate.

**Administrators only.** An ordinary member or a non-member is refused with ``denied``.

Pending invitations are absent here; ``list_organization_invites`` lists them and ``invite_organization_member`` sends one (both administrator-only).

**Arguments**

- `organization_id` — UUID of the organization.
- `role` — Keep only members holding this role — ``OWNER``, ``ADMIN``, ``CONTRIBUTOR``, ``MEMBER`` or ``BILLING``.
- `status` — Keep only this membership status, e.g. ``ACTIVE`` or ``SUSPENDED``.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `organization_id` | string | yes |  | — |
| `role` | string | no | `None` | — |
| `status` | string | no | `None` | — |

**Returns** `array` — `List[MembershipResponse]`

### `list_organizations`

*List your organizations*

**Scope** `aipods:read` · **Read-only**

List the organizations the authenticated caller belongs to.

Returns an array; each item carries
``organization_id`` (and an ``id`` alias), ``name``, ``slug``, ``status``,
``roles`` (e.g. ``["ARCHITECT"]``, ``["OWNER"]``) and ``membership_type``
(``"MEMBER"`` for a direct org membership, ``"GUEST"`` for an org reached
only via a cross-org project role such as ARCHITECT/CLIENT).

Each item also carries ``project_count`` — the projects the caller can
reach in that organization — and ``member_count``, its active members;
``member_count`` is null for a ``GUEST`` organization. The result opens the
organizations panel.

Use this to let the user pick an organization first — instead of paging
through every project — and then call ``list_projects`` scoped to the
chosen ``organization_id``.

**Arguments**

- `role` — Accepted and not applied: every organization is returned. Filter on each item's ``roles`` and ``membership_type``.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `role` | string | no | `None` | — |

**Returns** `array` — `List`

### `list_plans`

*List a project's plans*

**Scope** `aipods:read` · **Read-only**

List a project's plans, newest first, with pagination.

This is the only project-wide plan listing. Pass ``goal_id`` to narrow it to one goal; without it, one call answers for every goal in the project.

Work items are **not** included — the summary carries the plan's identity, version, type, status and stage. Use ``get_plan`` for one plan with its work items embedded.

**Arguments**

- `project_id` — UUID of the project.
- `goal_id` — Only plans belonging to this goal.
- `type` — Filter by plan type — ``HIGH_LEVEL``, ``EXECUTION``, ``STAGE`` or ``EXTERNAL``.
- `limit` — Results per page (1-200, default 50).
- `offset` — Pagination offset (default 0).

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `project_id` | string | yes |  | — |
| `goal_id` | string | no | `None` | — |
| `type` | string | no | `None` | — |
| `limit` | integer | no | `50` | ge=1, le=200 |
| `offset` | integer | no | `0` | ge=0 |

**Returns** `paginated` — `PaginatedResponse[PlanSummaryResponse]`

### `list_project_activity`

*List a project's activity log*

**Scope** `aipods:read` · **Read-only**

List a project's activity log entries, newest first, with pagination.

Distinct from ``get_recent_activity``: this is the full paginated log with filters, not the short merged feed.

**Arguments**

- `project_id` — UUID of the project.
- `category` — Filter by entry category.
- `priority` — Filter by entry priority.
- `since` — Only entries created after this ISO-8601 timestamp.
- `limit` — Results per page (1-200, default 50).
- `offset` — Pagination offset (default 0).

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `project_id` | string | yes |  | — |
| `limit` | integer | no | `50` | ge=1, le=200 |
| `offset` | integer | no | `0` | ge=0 |
| `category` | string | no | `None` | — |
| `priority` | string | no | `None` | — |
| `since` | string | no | `None` | — |

**Returns** `paginated` — `PaginatedResponse[ActivityLogEntryResponse]`

### `list_project_aipods`

*List a project's AI Pods*

**Scope** `aipods:read` · **Read-only**

List AI Pods for a project.

Each item carries ``aipod_id``, ``title``, ``status``, ``token_balance`` and ``net_cost_usd_cycle`` — the pod's USD cost for the current billing cycle. The service reports both; these figures carry no rate, so a dollar figure cannot be worked out from token counts.

Also carries ``aipod_type_id``, the pod's *type* — null for a pod enrolled without one. It is not the ``aipod_id``, and the two are not interchangeable. Where a view lists an AI Pod's capabilities, that field is the argument it takes.

**Arguments**

- `project_id` — UUID of the project.
- `limit` — Results per page (1-200, default 50).
- `offset` — Pagination offset (default 0).

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `limit` | integer | no | `50` | — |
| `offset` | integer | no | `0` | — |
| `project_id` | string | yes |  | — |

**Returns** `paginated` — `PaginatedResponse[AIPodListResponse]`

### `list_project_decisions`

*List a project's decisions*

**Scope** `aipods:read` · **Read-only**

List a project's recorded decisions, newest first, each with the question behind it and its response trail.

Start here to see what a project has decided, or what is waiting on someone: filter ``status=proposed`` for the decisions still awaiting an answer. A decision is a durable record of a choice, not a task or a stage — for execution state use the dashboard and activity reads instead.

Answers ``not_found`` when the deployment has project decisions turned off, which is not the same as an unknown project.

**Arguments**

- `project_id` — UUID of the project.
- `status` — Keep only ``proposed``, ``confirmed`` or ``revoked`` decisions.
- `category` — Filter by the free-text category the author assigned.
- `limit` — Results per page (1-200, default 50).
- `offset` — Pagination offset (default 0).

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `project_id` | string | yes |  | — |
| `status` | string — `proposed` \| `confirmed` \| `revoked` | no | `None` | — |
| `category` | string | no | `None` | — |
| `limit` | integer | no | `50` | ge=1, le=200 |
| `offset` | integer | no | `0` | ge=0 |

**Returns** `paginated` — `PaginatedResponse[DecisionResponse]`

### `list_project_members`

*List project members*

**Scope** `aipods:read` · **Read-only**

List the people working on one project — who they are and what role each holds on it.

This is a project's team, **not an organization's roster** — ``list_organization_members`` answers that different, larger question; reach for it only when the question is explicitly about the organization. Use ``list_projects`` to find the ``project_id``.

**Architects may be presented as one entry.** The platform collapses every architect into a single synthetic ``Glob.AI`` row unless the caller qualifies to see real identities, so a client often gets their own contacts plus one ``Glob.AI`` entry standing for the whole delivery team. That is deliberate: the entry is not a team of one, and the fold is not missing data.

Each row carries email, project roles (``CLIENT``, ``ARCHITECT`` — separate from organization roles), membership status and join date. Requires read access to the project; a credential limited to a single run or stage cannot call it.

**Arguments**

- `project_id` — UUID of the project, from ``list_projects``.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `project_id` | string | yes |  | — |

**Returns** `paginated` — `MemberListResponse`

### `list_projects`

*List your projects*

**Scope** `aipods:read` · **Read-only**

List the caller's projects with optional filters and pagination.

Only projects the authenticated caller is a member of are returned. Each
item includes the project's ``organization_id`` and ``organization_name``
when the project is attached to an organization, so a project can be
named under its organization.

**Arguments**

- `status` — Optional filter for project status.
- `organization_id` — Optional UUID to scope projects to a single organization (pair with ``list_organizations`` to let the user pick an org first, then list only that org's projects).
- `role` — Optional role filter — ``"ARCHITECT"`` or ``"CLIENT"``. Returns only projects where the caller holds that role.
- `search` — Optional case-insensitive substring match on the project name.
- `limit` — Results per page (1-200, default 50).
- `offset` — Pagination offset (default 0).

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `limit` | integer | no | `50` | — |
| `offset` | integer | no | `0` | — |
| `organization_id` | string | no | `None` | — |
| `role` | string | no | `None` | — |
| `search` | string | no | `None` | — |
| `status` | string | no | `None` | — |

**Returns** `paginated` — `PaginatedResponse[ProjectResponse]`

### `mark_goal_ready`

*Mark a goal ready for planning*

**Scope** `aipods:execute` · **Writes** destructive=true, idempotent=false, open-world=false

Mark a Draft goal ready: it moves to review by the project's architects (``PLANNING``) and the platform starts drafting its plan. Execution still waits for the project to be started.

Only a live Draft (``CREATED``, not deleted) can be marked; anything else is refused with a conflict. A goal already marked ready is one of those, but so is one the organization's platform migration is holding back, so after a conflict read the goal with ``get_goal`` before treating it as done.

**Arguments**

- `goal_id` — UUID of the Draft goal.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `goal_id` | string | yes |  | — |

**Returns** `object` — `MarkReadyResponse`

### `mark_inbox_item_read`

*Mark an inbox item read or unread*

**Scope** `aipods:inbox` · **Writes** destructive=true, idempotent=true, open-world=false

Mark an inbox item as read or unread.

**Arguments**

- `inbox_item_id` — UUID of the inbox item.
- `read` — True to mark as READ, False to mark as UNREAD.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `inbox_item_id` | string | yes |  | — |
| `read` | boolean | no | `True` | — |

**Returns** `object` — `InboxItemResponse`

### `propose_decision`

*Record or propose a decision*

**Scope** `aipods:decisions:write` · **Writes** destructive=true, idempotent=false, open-world=false

Record a decision, or put one forward for the client to answer.

``status`` picks which: ``confirmed`` (default) records something already settled; ``proposed`` puts it forward, and the decision waits for ``respond_to_decision``. ``origin`` says how it was reached and shapes display — ``boolean`` for yes/no, ``choice`` when options were offered, ``open_question`` for free text, ``direct`` when there was no question. The first three require their answer here (``answer``, or ``selected_ids``) even on a proposal, so a proposal with no answer yet takes ``direct``, with the question in ``statement``. To put an existing artifact in front of the client, an architect sends it for approval as a deliverable instead, which links the decision to the artifact; this tool cannot.

Answers ``not_found`` when the deployment has project decisions turned off. A statement close to an existing one in the same ``category`` is not refused: the decision is created and the response carries a ``warning`` naming the other. The check is a best-effort text comparison made only when ``category`` is given, so a response without a warning does not mean nothing conflicts.

**Arguments**

- `project_id` — UUID of the project.
- `statement` — What was decided, in one sentence (1-500 characters).
- `origin` — How it was reached — an object whose ``kind`` is one of the four above.
- `status` — ``confirmed`` (default) to record, ``proposed`` to ask.
- `category` — Free-text grouping label (up to 80 characters).
- `goal_id` — UUID of the goal this decision relates to.
- `conversation_id` — UUID of the conversation it came out of.
- `decided_by_user_id` — UUID of the decider for a confirmed decision; defaults to the calling principal. For proposed decisions the server always records the calling principal, regardless of this value; another member must approve.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `project_id` | string | yes |  | — |
| `statement` | string | yes |  | min_length=1, max_length=500 |
| `origin` | object (one of: BooleanOrigin, ChoiceOrigin, OpenQuestionOrigin, DirectOrigin, discriminated on `kind`) | yes |  | — |
| `status` | string — `proposed` \| `confirmed` | no | `'confirmed'` | — |
| `category` | string | no | `None` | max_length=80 |
| `goal_id` | string | no | `None` | — |
| `conversation_id` | string | no | `None` | — |
| `decided_by_user_id` | string | no | `None` | — |

**Returns** `object` — `DecisionResponse`

### `remove_organization_member`

*Remove an organization member*

**Scope** `aipods:organization:write` · **Writes** destructive=true, idempotent=true, open-world=false

Remove somebody from an organization, ending their membership and every role it carried.

One-way: restoring the person means a fresh invitation and a new membership, not the one they had. When the intent is temporary — "revoke their access" usually is — ``set_organization_member_status`` with ``SUSPENDED`` is the reversible option. Check the cost first with ``list_member_project_access``: that access ends with the membership, except a platform architect's project roles.

Administrators only. Removing somebody twice is refused, not ignored — the second call reports the member does not exist, which does not mean the first failed. Removing the organization's only owner is refused as a conflict, and so is removing a member who holds ``ADMIN`` where Glob.AI OS manages the organization's admins, until an OS admin takes the role back. A membership that follows the person's own Glob.AI OS organization is refused too; it is changed in Glob.AI OS. Not the tool for leaving an organization yourself; nothing in this catalog does that.

**Arguments**

- `organization_id` — UUID of the organization.
- `user_id` — UUID of the member, from ``list_organization_members``.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `organization_id` | string | yes |  | — |
| `user_id` | string | yes |  | — |

**Returns** `object` — `None`

### `rename_project`

*Rename a project*

**Scope** `aipods:execute` · **Writes** destructive=true, idempotent=true, open-world=false

Rename a project. The name is cleaned the way the web app cleans it (accents transliterated, symbols removed, each word capitalised) and must be at most 100 characters after cleaning. A name another project in the organization already uses is refused with a conflict. Only the project's client side may rename it; an architect is refused.

**Arguments**

- `project_id` — UUID of the project.
- `name` — The new name.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `project_id` | string | yes |  | — |
| `name` | string | yes |  | min_length=1, max_length=255, pattern=\S |

**Returns** `object` — `ProjectResponse`

### `resend_organization_invite`

*Resend an invitation*

**Scope** `aipods:organization:write` · **Writes** destructive=true, idempotent=false, open-world=true

> ⚠ **Sends email or starts work:** Sends another email to the original address, with a new link: the links in earlier emails stop working.

Send an outstanding invitation again, to the address it was originally issued to.

**This sends mail to a real person**, and calling it twice sends two emails. Each resend issues a new link, so the links in earlier emails stop working. The address, roles and identity are unchanged, which is why this is not a way to correct a mistake. To change who is invited or in what role, revoke the invitation and issue a new one.

Reach for it when an invitation was missed or has aged, not when it was wrong.

As with a first invitation, a blocklisted address gets a success response and no email.

Administrators only; an ordinary member is refused. ``list_organization_invites`` supplies the ``invite_id``. An invitation that has already been accepted, declined or revoked is refused rather than resent, and so is any invitation while the organization has no active subscription. Where Glob.AI OS manages the organization's admins, an invitation that carries ``ADMIN`` is refused as an argument error; revoke it and invite again without ``ADMIN``.

**Arguments**

- `organization_id` — UUID of the organization.
- `invite_id` — UUID of the invitation, from ``list_organization_invites``.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `organization_id` | string | yes |  | — |
| `invite_id` | string | yes |  | — |

**Returns** `object` — `InviteResponse`

### `respond_to_decision`

*Approve or reject a decision*

**Scope** `aipods:decisions:respond` · **Writes** destructive=true, idempotent=false, open-world=false

Answer a proposed decision on the caller's own behalf — approve it or reject it.

This is how a decision awaiting a response gets settled, and it records who answered and why. It applies to decisions with status ``proposed``; anything already confirmed or revoked is refused.

``reason`` is rejected outright on an approval and required on a rejection. The proposer cannot approve their own decision (that is refused with ``denied``), but may reject it to withdraw it.

Requires its own permission, which authoring a decision does not grant.

Answers ``not_found`` when the deployment has project decisions turned off, and ``conflict`` when the decision is not awaiting a response — which is what a second answer to the same decision gets, including when someone else answered first.

**Arguments**

- `project_id` — UUID of the project.
- `decision_id` — UUID of the decision to answer.
- `action` — ``approve`` or ``reject``.
- `reason` — Why it was rejected (up to 1000 characters). Omit when approving.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `project_id` | string | yes |  | — |
| `decision_id` | string | yes |  | — |
| `action` | string — `approve` \| `reject` | yes |  | — |
| `reason` | string | no | `None` | max_length=1000 |

**Returns** `object` — `DecisionResponse`

### `revoke_organization_invite`

*Revoke an invitation*

**Scope** `aipods:organization:write` · **Writes** destructive=true, idempotent=true, open-world=false

Withdraw an outstanding invitation, so the address it was sent to can no longer use it to join.

One-way: a revoked invitation cannot be reinstated, and issuing a fresh one sends a new email. Revoking an invitation that has already been revoked, accepted or declined is **refused** rather than ignored — so a retry after an uncertain first call returns an error, and that error does not mean the first call failed.

The recipient is not told. The link simply stops working — so if the invitation was sent in error to someone who might try it, that is worth saying out loud to whoever asked.

Administrators only. ``list_organization_invites`` supplies the ``invite_id``.

**Arguments**

- `organization_id` — UUID of the organization.
- `invite_id` — UUID of the invitation, from ``list_organization_invites``.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `organization_id` | string | yes |  | — |
| `invite_id` | string | yes |  | — |

**Returns** `object` — `None`

### `set_organization_member_roles`

*Set a member's roles*

**Scope** `aipods:organization:write` · **Writes** destructive=true, idempotent=true, open-world=false

Replace a member's complete set of organization roles with the roles given.

**This replaces rather than adds**: any role not in the list is removed. The resulting set is the member's current roles (``get_organization_member`` or ``list_organization_members``) with the change applied: "add X" is an instruction about the difference.

``roles`` takes only ``CONTRIBUTOR``, ``MEMBER`` and ``BILLING``; ``OWNER`` and ``ADMIN`` are granted in the console, not here. So **on an owner or admin, this call removes those roles**.

Administrators only, and changing an owner's roles additionally requires an owner caller. The refusal is a bare denial that does not say which rule fired. Taking ``OWNER`` from the organization's only owner is refused as a conflict.

Where Glob.AI OS manages the organization's admins, an ``ADMIN`` the member already holds is kept, because it is granted and taken back only there.

**Arguments**

- `organization_id` — UUID of the organization.
- `user_id` — UUID of the member, from ``list_organization_members``.
- `roles` — The complete role set afterwards, at least one, from ``CONTRIBUTOR``, ``MEMBER`` and ``BILLING`` — anything omitted is removed.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `organization_id` | string | yes |  | — |
| `user_id` | string | yes |  | — |
| `roles` | array[string] — `CONTRIBUTOR` \| `MEMBER` \| `BILLING` | yes |  | min_length=1 |

**Returns** `object` — `MembershipResponse`

### `set_organization_member_status`

*Suspend or restore a member*

**Scope** `aipods:organization:write` · **Writes** destructive=true, idempotent=true, open-world=false

Suspend a member's access to an organization, or restore it.

Suspending keeps the membership and its roles but stops the person reaching anything in the organization; it is the reversible alternative to ``remove_organization_member``, and the right one when the question is "revoke their access for now". Reactivating restores exactly what they had.

The member is not notified either way — they simply find they cannot get in — so if somebody should know, that has to happen elsewhere.

Administrators only; an ordinary member is refused. Suspending the organization's only owner is refused, and so is suspending a member who holds ``ADMIN`` where Glob.AI OS manages the organization's admins, until an OS admin takes the role back. Restoring a member is refused while the organization has no active subscription. A membership that follows the person's own Glob.AI OS organization cannot be changed here in either direction; it is changed in Glob.AI OS.

**Arguments**

- `organization_id` — UUID of the organization.
- `user_id` — UUID of the member, from ``list_organization_members``.
- `status` — ``SUSPENDED`` to revoke access, ``ACTIVE`` to restore it.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `organization_id` | string | yes |  | — |
| `user_id` | string | yes |  | — |
| `status` | string | yes |  | — |

**Returns** `object` — `MembershipResponse`

### `update_decision`

*Amend or revoke a decision*

**Scope** `aipods:decisions:write` · **Writes** destructive=true, idempotent=false, open-world=false

Amend or revoke a decision that has already been recorded.

This is the author's tool, not the answerer's. ``respond_to_decision`` is how the person answering approves or rejects a *proposed* decision. Setting ``status`` here does not answer one, and only a revocation records a response.

Revoking requires ``reason``, whoever revokes. A revoked decision can be confirmed again by another member. The recorded proposer/decider cannot move their own decision into ``confirmed``, including after revocation; that is refused with ``denied``.

Omitted arguments are left unchanged. A category cannot be cleared through this tool — omitting it keeps the existing value.

Answers ``not_found`` when the deployment has project decisions turned off, and ``invalid_arguments`` when a revocation arrives without a reason. Sending the status a decision already has changes nothing.

**Arguments**

- `project_id` — UUID of the project.
- `decision_id` — UUID of the decision.
- `statement` — Replacement statement (1-500 characters).
- `category` — Replacement grouping label (up to 80 characters).
- `status` — ``proposed``, ``confirmed`` or ``revoked``.
- `reason` — Why, required when revoking (up to 1000 characters).

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `project_id` | string | yes |  | — |
| `decision_id` | string | yes |  | — |
| `statement` | string | no | `None` | min_length=1, max_length=500 |
| `category` | string | no | `None` | max_length=80 |
| `status` | string — `proposed` \| `confirmed` \| `revoked` | no | `None` | — |
| `reason` | string | no | `None` | max_length=1000 |

**Returns** `object` — `DecisionResponse`

### `update_goal_content`

*Edit a goal*

**Scope** `aipods:execute` · **Writes** destructive=true, idempotent=true, open-world=false

Edit a goal's title, description or requirements document.

Send only the fields to change; at least one is required. This does not change status (use ``update_goal_status``) and cannot edit a deleted goal (restore it first). The platform checks the caller's access to the goal; a refusal is final.

**Arguments**

- `goal_id` — UUID of the goal.
- `goal_title` — New title (1-255 characters).
- `description` — New description (up to 2000 characters).
- `requirements_document` — New requirements document (markdown).

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `goal_id` | string | yes |  | — |
| `goal_title` | string | no | `None` | min_length=1, max_length=255, pattern=\S |
| `description` | string | no | `None` | max_length=2000 |
| `requirements_document` | string | no | `None` | — |

**Returns** `object` — `GoalResponse`

### `update_goal_status`

*Update a goal's status*

**Scope** `aipods:execute` · **Writes** destructive=true, idempotent=true, open-world=false

Update the status of a goal.

**Three statuses cannot be left through this call.** ``COMPLETED``, ``FAILED`` and ``CANCELLED`` are terminal here, so this call is one-way. Resuming a failed or cancelled goal is a separate action this tool cannot take. ``COMPLETED`` additionally settles the goal's spend permanently. Reaching ``CANCELLED`` stops work already running.

The permitted moves are ``CREATED`` -> ``IN_PROGRESS`` | ``FAILED`` | ``CANCELLED``; ``PLANNING`` -> ``IN_PROGRESS`` | ``FAILED`` | ``CANCELLED``; ``IN_PROGRESS`` -> ``COMPLETED`` | ``FAILED`` | ``CANCELLED``. Anything else is refused with a conflict. Re-sending the goal's current status is accepted and changes nothing. ``PLANNING`` cannot be set here and is refused as an invalid argument: ``mark_goal_ready`` moves a Draft there.

**What the caller may do depends on their role, and the two refusals look different.** Moving a goal to ``FAILED`` always requires the cancel permission, which only an architect holds. Moving it to ``CANCELLED`` once the goal has work — a plan or a running ladder — requires that permission or being the goal's own client, while a goal with neither may be cancelled by any member who can write to it. **Every other move requires the status-advance permission, which a client does not hold**: a client can cancel a goal and can never advance one. A refusal on those grounds is a denial, not a conflict, and re-trying it will not help.

Read ``can_cancel`` on the goal before offering a cancellation: it is computed against the caller's own roles. ``allowed_transitions`` is **not** — it reports what the state machine permits regardless of who is asking, so it can rule a move out but never rule one in.

**Arguments**

- `goal_id` — UUID of the goal.
- `status` — New status — ``CREATED`` | ``IN_PROGRESS`` | ``COMPLETED`` | ``FAILED`` | ``CANCELLED``.

| Argument | Type | Required | Default | Constraints |
| --- | --- | --- | --- | --- |
| `goal_id` | string | yes |  | — |
| `status` | string | yes |  | — |

**Returns** `object` — `GoalResponse`
