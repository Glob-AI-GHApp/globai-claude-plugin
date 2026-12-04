# Glob.AI plugin

The official Glob.AI plugin for Claude, published by Globant. It connects Claude
to your AI Pods projects on Glob.AI: what needs you, how goals are progressing,
deliverables waiting on your approval, the project decisions ledger, the inbox,
and your organization's members, seats and spend. You can also create and edit
goals, start approved work, answer decisions and manage invitations, and the
plugin has Claude confirm each of those with you first.

The plugin is in [`globai/`](./globai/). Its [README](./globai/README.md) covers
sign-in, commands, skills and data handling in full.

## Install

You need a Glob.AI account that belongs to an organization or a project. There
is no key to copy and nothing to configure: you sign in with your Glob.AI
account in the browser.

- **From the plugin directory.** Add **Glob.AI** from Claude's plugin directory,
  then connect it as the [plugin's README](./globai/README.md#get-started)
  describes.
- **From this repository, in Claude Code.** Run `claude plugin marketplace add`
  with this repository's address, then `claude plugin install glob-ai-native-services@globant-globai`.

## Data and privacy

The plugin runs no scripts, hooks or local servers, stores nothing, and has no
telemetry of its own. What it sends, where it goes, and which tools send email
or start billed work is listed in the [plugin's Data
section](./globai/README.md#data). How Glob.AI handles that data is in its
[privacy and legal terms](https://glob.ai/en/legal).

## Help

- Sign-in trouble: run `/glob-ai-native-services:connect` in Claude Code.
- Product documentation: [docs.glob.ai](https://docs.glob.ai).

## Contributing

Every file here is generated from the Glob.AI MCP server's own catalog, so the
plugin cannot describe a tool the server does not serve. Edits made here are
overwritten by the next release, so pull requests are not merged into this
repository; each release replaces its contents.

## License

The plugin is licensed under the [Apache License 2.0](./LICENSE). The license
does not grant permission to use the Glob.AI or Globant names, logos or
trademarks.
