# Side effects

53 tools, of which **16 write** and **16 are destructive**.

`destructive` means the host asks before the call. It marks an effect you cannot take back by calling again (discarding or overwriting state, sending an email, recording a final answer, starting billed AI work) and every write the listed view serves. `idempotent` means a second identical call leaves the state the first one produced — it is not a retry licence, since no tool accepts an idempotency key.

Confirm with the user before any call in the first two sections.

## Destructive — the host asks first

| Tool | Scope | Idempotent |
| --- | --- | --- |
| `create_goal` | `aipods:execute` | yes |
| `execute_goal` | `aipods:execute` | no |
| `invite_organization_member` | `aipods:organization:write` | no |
| `mark_goal_ready` | `aipods:execute` | no |
| `mark_inbox_item_read` | `aipods:inbox` | yes |
| `propose_decision` | `aipods:decisions:write` | no |
| `remove_organization_member` | `aipods:organization:write` | yes |
| `rename_project` | `aipods:execute` | yes |
| `resend_organization_invite` | `aipods:organization:write` | no |
| `respond_to_decision` | `aipods:decisions:respond` | no |
| `revoke_organization_invite` | `aipods:organization:write` | yes |
| `set_organization_member_roles` | `aipods:organization:write` | yes |
| `set_organization_member_status` | `aipods:organization:write` | yes |
| `update_decision` | `aipods:decisions:write` | no |
| `update_goal_content` | `aipods:execute` | yes |
| `update_goal_status` | `aipods:execute` | yes |

## Email and started work

4 tools also send email or start work, which their annotations do not show. Like every destructive effect, no later call takes these back.

- **`create_goal`** — Emails the project's architects once for each goal it creates.
- **`execute_goal`** — Starts AI work whose usage is billed.
- **`invite_organization_member`** — Sends an email to the address given.
- **`resend_organization_invite`** — Sends another email to the original address, with a new link: the links in earlier emails stop working.

## Reading a failure

**The upstream error body is never forwarded.** A failed call returns one of these outcomes and a fixed sentence. The sentence names an invalid argument's field, or the cause where it is on a fixed list, such as no free seat. Anything else comes back with no reason, so read the tool's own description for the preconditions before retrying.

| Outcome | Means | Retry? |
| --- | --- | --- |
| `success` | — | — |
| `invalid_arguments` | Rejected by validation, here or by the service; nothing changed | After fixing the arguments, or the state the tool's description asks for |
| `not_found` | The resource does not exist **or is not visible to you** | No |
| `conflict` | The transition disagrees with current state | Only after re-reading state |
| `denied` | Refused for the calling principal, or the tool is off this profile | No |
| `result_too_large` | Over 120 KiB | Narrow the request — fewer items, smaller page |
| `dependency_error` | The service could not complete it | Once, then report |

A write that returns `dependency_error` is **ambiguous, not failed**: it may have landed. A `conflict` means this call changed nothing, but after an earlier attempt it may be that attempt which landed. Unless the tool's own description says what the outcome means for it, re-read the resource before calling again: no tool carries an idempotency key, so nothing is replayed automatically.
