# Scopes

This plugin's tools use 6 scopes. There is no wildcard and no whole-catalog scope.

Only `aipods:read` and `aipods:execute` are advertised as sufficient for basic use. Everything else is reached by stepping up. Every tool is listed whatever the sign-in holds; calling one without its scope returns **403** naming the scopes to request — those held plus the one the tool needs — and each tool declares its scope in `_meta.securitySchemes`.

The `aipods:decisions:*` pair governs the project **decisions ledger**, and `:write` (authoring one) never implies `:respond` (answering one).

| Scope | Tools | Advertised as minimal |
| --- | --- | --- |
| `aipods:read` | 34 | yes |
| `aipods:execute` | 6 | yes |
| `aipods:inbox` | 4 |  |
| `aipods:decisions:write` | 2 |  |
| `aipods:decisions:respond` | 1 |  |
| `aipods:organization:write` | 6 |  |

## What each scope gates

**`aipods:read`** — `get_activity_summary`, `get_artifact`, `get_artifact_content`, `get_dashboard_overview`, `get_dashboard_stats`, `get_decision`, `get_goal`, `get_goal_context`, `get_goal_task_breakdown`, `get_organization_daily_usage`, `get_organization_member`, `get_organization_seat_usage`, `get_organization_usage`, `get_organization_usage_by_project`, `get_plan`, `get_plan_content`, `get_plan_work_items`, `get_planning_ladder`, `get_project`, `get_recent_activity`, `get_status`, `get_token_usage_daily`, `list_deliverables`, `list_goals`, `list_member_project_access`, `list_organization_invites`, `list_organization_members`, `list_organizations`, `list_plans`, `list_project_activity`, `list_project_aipods`, `list_project_decisions`, `list_project_members`, `list_projects`

**`aipods:execute`** — `create_goal`, `execute_goal`, `mark_goal_ready`, `rename_project`, `update_goal_content`, `update_goal_status`

**`aipods:inbox`** — `get_inbox_item`, `get_inbox_unread_count`, `list_inbox_items`, `mark_inbox_item_read`

**`aipods:decisions:write`** — `propose_decision`, `update_decision`

**`aipods:decisions:respond`** — `respond_to_decision`

**`aipods:organization:write`** — `invite_organization_member`, `remove_organization_member`, `resend_organization_invite`, `revoke_organization_invite`, `set_organization_member_roles`, `set_organization_member_status`
