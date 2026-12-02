---
name: globai-connection
description: Sign in to Glob.AI (AI Pod Hub), or work out why the connection stopped working. Use when Glob.AI tools are missing or failing, when sign-in is needed or has expired, when a call returns 401, 403 asking for more access, 429 or a denied outcome, or when the user asks how to set up or reconnect Glob.AI.
---


# Signing in to Glob.AI

Glob.AI signs in by OAuth. The plugin carries the server's address, and the host
runs the whole flow, so there is nothing to configure and no credential to handle.
Never ask the user for a password, a one-time code or a token.

| Endpoint | Sign-in |
| --- | --- |
| `https://mcp.aipods.glob.ai` | OAuth |

## What the connector needs

A Glob.AI account, and one sign-in by the user:

- **Claude Code:** `/mcp`, select `globai`, authenticate.
- **claude.ai and Cowork:** the plugin's **Connectors** tab. On a Team or Enterprise
  plan, an owner adds the connector for the organization first.

A browser window opens, the user signs in through Glob OS, and they approve the
access requested. The host then refreshes its 15-minute access token on its own.

If `globai` tools are listed, the connection works, and a single failure is an
authorization or argument problem rather than a setup one.

## The monthly reconnect

A grant expires 30 days after sign-in, however often it was used. A connection that
worked for a month and now asks for sign-in is expected, and the user connects
again the same way. Nothing on Glob.AI is lost.

## When a tool asks for more access

Sign-in starts with `aipods:read` and `aipods:execute`. Every tool is listed
whatever the sign-in holds. Calling one that needs more returns a **403** with
`insufficient_scope`, naming the scopes to request: the ones held plus the one the
tool needs. The host can ask the user to approve them, and the call is then made
again. Tell the user what the permission is for.

## Reading a refusal

| Symptom | Cause | What to do |
| --- | --- | --- |
| No `globai` tools listed | Not connected yet | Have the user connect, as above |
| **401** | The sign-in expired or was revoked | Have the user connect again |
| **403** `insufficient_scope` | The tool needs a permission not yet granted | Have the user approve it, then retry |
| **429** | 1200 requests per 60 seconds per user | Honour `Retry-After` |
| `denied` outcome | Glob.AI refused this account, usually for its role | Not a sign-in problem. Do not retry |
| `not_found` outcome | The item does not exist, or this account cannot see it | Check the identifier. Do not retry |

## Reference

- `references/connection-and-auth.md` — the sign-in flow, step by step.
- `references/scopes-and-profiles.md` — every scope this plugin's tools need, and
  which tools each one gates.
