---
name: connect
description: Get signed in to Glob.AI — what the connector needs, the monthly reconnect, and what a request for more access means.
---


Help the user sign in to Glob.AI (AI Pod Hub), or work out why a sign-in stopped
working.

**The user signs in themselves.** Never ask for a password, a one-time code or a
token in this conversation, and do not try to complete the sign-in for them. There
is nothing to install or configure, and nothing to run on this machine.

## Is it already working?

If Glob.AI tools are listed in this session, call `list_projects` with `limit` 1.
It is a read and opens no panel. If it succeeds, tell the user they are connected
and stop.

## What the connector needs

A Glob.AI account, and one sign-in. The plugin already carries the server's
address.

- **Claude Code:** the user runs `/mcp`, selects `globai` and authenticates.
- **claude.ai and Cowork:** the user opens this plugin's **Connectors** tab and
  connects it. On a Team or Enterprise plan, an owner adds the connector for the
  organization first, and each member then connects with their own account.

A browser window opens. The user signs in through Glob OS and approves the access
requested.

## It worked before and has stopped

A grant expires 30 days after the user signed in, however often it was used. So a
connection that worked for a month and now fails or asks for sign-in is expected.
The user connects again the same way, and nothing is lost.

## A 403 asking for more access

Sign-in starts with reading and basic work. A tool that needs more returns a 403
that names the permission it needs, and the host can ask the user to approve it.
The user approves, and the call is made again. Tell them what the permission is
for before they do.

That is different from a `denied` outcome. There, Glob.AI itself refused the
account, usually because of the user's role in the organization or project. Asking
for more access will not help, so say so rather than sending them round the
sign-in again.

## Report

Two lines: whether Glob.AI is connected, and anything the user has to do next.
