# The Glob.AI domain model

Read this before the tool catalog — most wrong tool choices are a
wrong mental model, not a missing tool.

---

## The shape

```
Organization ──┬── members, roles, invitations, seats, usage
               │
               └── Project ──┬── members
                             ├── AI Pods            (the agents that do the work)
                             ├── activity log       (what happened)
                             ├── decisions ledger   (what was agreed)
                             ├── inbox              (what needs attention)
                             ├── artifacts          (what was produced)
                             └── Goal ──┬── [ladder goal]  capability execution
                                        │                   └── stage executions
                                        │                        ├── gates
                                        │                        └── handoffs
                                        └── [legacy goal]   Plan
                                                             ├── work items (a DAG)
                                                             └── Run → Job
```

**Organization** holds people and pays the bills: membership, roles,
invitations, seat usage against a tier cap, and token/cost reporting.

**Project** is the unit of work. Everything below it is scoped to one project.

**AI Pod** is a configured agent with a set of capabilities. A project's pods
are what its goals are executed by.

**Goal** is an objective, written up from a requirements statement by the
platform's own requirements agent. Its status moves
`CREATED → PLANNING → IN_PROGRESS → {COMPLETED | FAILED | CANCELLED}`. The last
three are **terminal** — no transition leaves them.

**Artifact** is anything produced: a document, a report, a delivered file. It
carries a status (`DRAFT → FOR_REVIEW → APPROVED | REJECTED | RETRACTED`) and an
audience. A **deliverable** is simply an artifact whose audience is the client.

---

## The one distinction that matters most: two kinds of goal

A goal is executed one of two ways, and **the tools do not overlap**.

### Planning-ladder goals — the current model

A goal has a **capability execution** — a tree of **stage executions**, each a
step the platform runs, gates, or hands off. Leaf stages are its tasks.

- Read the whole tree at once with `get_planning_ladder`.
- Read its flattened task list with `get_goal_task_breakdown`.
- A gate on a stage is approved in the web app.
- `execute_goal` flips an approved-but-parked run from `READY` to `ACTIVE`, which
  starts billed work.

### Legacy goals — the older model

A goal has **plans**, and a plan has **work items** in a dependency DAG.

- `list_plans` / `get_plan` / `get_plan_work_items`.

### Telling them apart

Read the goal. **`tasks_total` is a number for a ladder goal and `null` for a
legacy one.** `get_goal_task_breakdown` answers `not_found` on a legacy goal —
that means "wrong model", not "no tasks", so switch to `list_plans` rather than
reporting the goal as empty.

One caveat on the breakdown: a leaf that has not spawned yet carries a synthetic
`planned:<spawning stage execution id>:<stage definition id>` in place of a real
`stage_exec_id`. It is stable enough to use as a list key and is not a stage
execution id.

---

## The other distinction that catches people: two "decision" surfaces

They share a word and nothing else.

| | **Stage gates** | **Decisions ledger** |
| --- | --- | --- |
| What | A step of a ladder awaiting approval | A record of something the team agreed |
| Where you act | The web app | `propose_decision`, `update_decision`, `respond_to_decision`, `list_project_decisions`, `get_decision` |
| Lives on | A stage execution | A project |

Within the ledger, authoring and answering are also separate:
`propose_decision` records or puts forward a decision, `respond_to_decision`
answers one — and holding `:write` never implies `:respond`.

An architect sending a deliverable for approval bridges the two worlds: it puts
an artifact in front of the client *as* a proposed decision linked to it.

---

## Permissions you will meet

The MCP scope is only the outer gate. Inside, the platform applies its own role
rules, and the two produce different failures:

- **A scope failure** is an HTTP **403** that names the scope to request.
- **A platform role failure** arrives as the `denied` outcome with no reason
  attached, because upstream error bodies are never forwarded. Some conflicts do
  name their cause, from a fixed list.

The layering that most often surprises: on `update_goal_status`, **a client-role
caller can cancel a goal but can never advance one.** Moving to `FAILED` always
needs the cancel permission; every other move needs status-advance, which a
client does not hold. Read `can_cancel` on the goal before offering a
cancellation — it is computed for the calling user. `allowed_transitions` is
not: it reports what the state machine permits regardless of who is asking, so
it can rule a move out but never rule one in.

