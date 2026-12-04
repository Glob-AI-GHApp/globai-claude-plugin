# Signing in to Glob.AI

Glob.AI speaks MCP over Streamable HTTP, and signs in by OAuth 2.1. A client that
is given the address below performs the whole flow itself.

| Endpoint | Sign-in |
| --- | --- |
| `https://mcp.aipods.glob.ai` | OAuth |

## The flow

1. The first request carries no credential and gets a **401** pointing at the
   server's protected-resource metadata.
2. The client reads that metadata to find the authorization server, then that
   server's metadata.
3. The client opens a browser for an authorization-code flow with **PKCE `S256`**.
4. The user signs in with **Glob.AI OS**. The authorization server delegates identity
   and never holds a password. They then consent to the scopes requested.
5. The client receives an access token that lasts **15 minutes** and a rotating
   refresh token, and refreshes on its own.

The server exchanges that token for a credential scoped to the same user, so the
token itself goes no further than the Glob.AI server.

## How long it lasts

A grant expires **30 days** after sign-in, however often it was refreshed. The user
then signs in again. Revoking the grant, or losing access to Glob.AI, ends it
sooner.

## Scopes

Sign-in asks for `aipods:read` and `aipods:execute`, the two advertised as enough
for basic use. Everything else is approved on demand. Every tool of this plugin's
view is listed whatever the sign-in holds, and calling one without its scope
returns **403** naming the scopes to request: the ones held plus the one the tool
needs, so approving exactly those loses nothing. Each tool also declares its scope
in `_meta.securitySchemes`. See `scopes-and-profiles.md`.

## When it does not work

| Symptom | Cause | What to do |
| --- | --- | --- |
| **401** | The sign-in expired or was revoked | Connect again |
| **403** `insufficient_scope` | The tool needs a scope not yet granted | Approve it and retry |
| **429** | 1200 requests per 60 seconds per user, charged before the scope check | Honour `Retry-After` |
| **413** | Request body over 4 MiB | Send less |
