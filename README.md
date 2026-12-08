# Gregale plugin for Claude Code

Deploy, diagnose and roll back Gregale apps from Claude Code. The plugin adds:

- Gregale's hosted MCP server (`https://api.gregale.dev/mcp`) via
  [`.mcp.json`](./.mcp.json). When Claude Code connects, authorize via OAuth in
  your browser, choose what the agent may do and which apps it may use;
- the `deploy` skill, which deploys the current project, verifies an application
  response and rolls back a broken release with your approval;
- the `diagnose` skill, which finds why an app is failing or slow from health,
  error groups, logs, and request timelines.

Both skills carry the same safe defaults: ask before rolling back production,
deleting apps or changing environment variables, and never ask you to paste a
token or secret into the chat.

## Install in Claude Code

```sh
/plugin marketplace add gregale-dev/gregale-claude-code-plugin
/plugin install gregale@gregale-dev
```

Or connect just the hosted MCP server directly:

```sh
claude mcp add --transport http gregale https://api.gregale.dev/mcp
```

The skills can also deploy with the `gregale` CLI; install it and log in (or set
`GREGALE_TOKEN`): https://gregale.dev/docs/install

## Data the plugin sends

The plugin runs no code on your machine. It points Claude Code at Gregale's
hosted MCP server and adds two skills.

- Sign-in uses OAuth in your browser. At consent you choose what the agent may
  do and which apps it may use. See connected agents and revoke any of them
  with `gregale mcp connection list` and `gregale mcp connection revoke`.
- When Claude calls a Gregale tool, the tool's arguments (for example an app
  name, a deployment ID or a log filter) go over HTTPS to
  `https://api.gregale.dev/mcp`, under your Gregale account. The results (app
  status, logs, error groups, release details) come back into your Claude
  session.
- If a skill runs the `gregale` CLI instead, the CLI calls the same Gregale API
  with your CLI login or `GREGALE_TOKEN`.
- The plugin sends nothing to anyone other than Gregale, and nothing at all
  until you connect.

Privacy policy: https://gregale.dev/privacy

## Guides

On [gregale.dev](https://gregale.dev):

- [Let Claude Code deploy to production safely](https://gregale.dev/articles/claude-code-deploy-production-safely)
- [Human approval before an AI agent changes production](https://gregale.dev/articles/ai-agent-production-approval)

## Links

- [Gregale agent guide](https://gregale.dev/docs/agents)
- [CLI & MCP setup](https://gregale.dev/docs/cli)
- [llms.txt](https://gregale.dev/llms.txt)

## License

Apache-2.0 — see [LICENSE](./LICENSE).
