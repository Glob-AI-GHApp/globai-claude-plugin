# Glob.AI

Follow your AI Pods projects on Glob.AI from Claude: what needs you, how goals
are progressing, deliverables waiting on your approval, the project decisions
ledger, the inbox, and your organization's members, seats and spend. You can also
create and edit goals, start approved work, answer decisions and manage
invitations. The plugin's guidance has Claude confirm each of those with you first.

| Field | Value |
| --- | --- |
| Plugin | `globai` |
| Tools | 53 |
| Endpoint | `https://mcp.aipods.glob.ai` |
| Sign-in | OAuth, in your browser |
| Commands (Claude Code) | `/glob-ai-native-services:connect`, `/glob-ai-native-services:status`, `/glob-ai-native-services:decisions` |

## Get started

You need a Glob.AI account that belongs to an organization or a project. There
is no key to copy and nothing to configure.

1. Add **Glob.AI** from the plugin directory. On a Team or Enterprise plan, an
   Owner may first have to make it available to your organization.
2. Connect it. In Claude Code, run `/mcp`, select `globai` and authenticate. In
   claude.ai and Cowork, open the plugin's **Connectors** tab and connect it.
3. Sign in with your Glob.AI account in the browser window that opens, and
   approve the access it asks for.

Then ask something like:

- "What needs my attention in Glob.AI?"
- "How is the billing project doing?"
- "Which decisions on the billing project are still waiting on an answer?"

Sign-in lasts 30 days. After that, connect again the same way. If you need help,
ask Claude to help you connect to Glob.AI; in Claude Code you can also run
`/glob-ai-native-services:connect`. If something still does not work, contact the Glob.AI team as
described in [Support and contact](https://docs.glob.ai/docs/glob-ai/help/support-and-contact).

## Commands

In Claude Code these are slash commands, namespaced as `/glob-ai-native-services:<command>`. In
claude.ai and Cowork they load as skills: ask for what they do in your own words.

| Command | What it does |
| --- | --- |
| `connect` | Sign-in help: what the connector needs, the monthly reconnect, and what a request for more access means. |
| `status [project]` | What needs you and what happened, across projects or for one. Read-only. |
| `decisions [project]` | The decisions ledger; never answers one unbidden. |

## Skills

- **`globai-native-services`** routes a request to the right tool and says what
  it needs, what it costs, and what it cannot undo. It carries the tool catalog,
  the domain model, common workflows and the side-effect tables.
- **`globai-connection`** covers sign-in, the monthly reconnect and a symptom
  table for refusals.

## Data

The plugin itself is guidance and one connector entry. It runs no scripts, hooks
or local servers, stores nothing, and has no telemetry of its own. Everything it
sends goes to these places, once you have connected:

| Where | What |
| --- | --- |
| `https://mcp.aipods.glob.ai` | The Glob.AI server. Every tool call goes here, with its arguments and the access token Claude got when you signed in in your browser. It passes the call on to the Glob.AI API at `aipods-api.glob.ai`, under a credential scoped to you. |
| `https://aipods-api.glob.ai` and Glob.AI OS | Sign-in. Your browser opens the first, which hands identity to Glob.AI OS, where you enter your credentials. Claude receives a 15-minute access token and a refresh token, never your password. |

What the tools send is what you and Claude put in their arguments:

- **Reads** send identifiers, filters, search text and date ranges.
- **Goals and projects** send the goal's requirements text, title, description
  and requirements document, and a project's name.
- **Decisions** send the statement, the question and answer behind it, your
  reason, its category, and what it relates to.
- **Invitations and members** send the address you invite, the roles, an optional
  note, and role or status changes for a member.

What comes back is what your account can see on Glob.AI: projects, goals, plans,
deliverables, decisions, activity, usage and spend, and, where your role allows,
the names and email addresses of members and invitees. Claude reads those results
to answer you.

Three kinds of tool reach beyond the conversation:

- **Invitations send email.** `invite_organization_member` and
  `resend_organization_invite` email the address given, and that cannot be unsent.
- **Creating a goal sends email.** `create_goal` emails the project's architects,
  once per goal.
- **`execute_goal` starts billed work.** It starts AI work whose usage is billed,
  and the first successful call cannot be undone.

How Glob.AI handles this data is in its [privacy and legal
terms](https://glob.ai/en/legal). Product documentation is at
[docs.glob.ai](https://docs.glob.ai).

