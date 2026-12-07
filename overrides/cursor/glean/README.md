# Glean for Cursor

Official Glean plugin for [Cursor](https://cursor.com) — enterprise search, code exploration,
and people discovery directly in your development workflow.

## Setup on your computer

### 1. Install the plugin

Install from the [Cursor marketplace](https://cursor.com/marketplace/glean).

### 2. Set up Glean

Start Cursor and prompt the harness to set up Glean, for example: `Set up
Glean for me`. Complete the browser OAuth flow when prompted, then return to
Cursor.

## Use Glean in hosted Cursor Cloud Agents

The plugin's setup signs in through a browser on the same machine as its local
MCP server. For hosted Cloud Agents, copy your server URL from the
[Glean MCP Configurator](https://developers.glean.com/guides/mcp/) and add it as
a custom HTTP MCP server in [Cursor Cloud Agents](https://cursor.com/agents).
Authorize the server there, enable it, and start a new Cloud Agent. Turn off the
plugin's MCP server for that run if it is also enabled.

The remote connection exposes the tools enabled on that Glean server. It does
not install the plugin's bundled skills, agents, or rules.

## What's Included

The plugin ships a library of skills (plus supporting agents and rules) that
auto-trigger by task — there's no per-skill install. They cover:

- **Enterprise search & knowledge** — find documents, Slack messages, and email; vet results for freshness and authority.
- **Code across repos** — explore implementations, find usage examples and similar code, identify code owners, and gather architectural context.
- **People & org** — find experts by contribution, and identify stakeholders for a change or project.
- **Meetings** — prep for upcoming meetings and catch up on what you missed.
- **Onboarding & projects** — ramp up on a team or area, read quick project status, and generate comprehensive project handoffs.
- **Personal productivity** — summarize your own activity, prep status updates, and surface what needs your attention.
- **Skill authoring** — discover automation opportunities and generate new skills.

The plugin provides a local Glean MCP server. If no Glean tools are visible,
ask the user to set up Glean by prompting the harness (for example, `Set up
Glean for me`).

## Requirements

- [Cursor](https://cursor.com) (latest version)
- A Glean account with MCP access

## Support

- [Glean MCP Documentation](https://docs.glean.com/mcp)
- [Glean Support](https://help.glean.com)
- [GitHub Issues](https://github.com/gleanwork/agent-plugins/issues)

## License

MIT — see [LICENSE](LICENSE) for details.
