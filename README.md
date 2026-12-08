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

## What the MCP server's tools can do

Gregale's hosted MCP server has read-only tools and tools that change your
Gregale account. A connection gets only what you choose on the OAuth consent
screen: "Inspect only" gives read-only tools (apps, deployments, logs, metrics,
health, errors, docs). "Deploy and manage apps" adds the tools below, limited to
the toolsets and apps you pick there.

With deploy access, the tools can:

- **Publish:** deploy code, container images and Git sources; promote a
  deployment to live traffic; roll out services and workers; promote one
  environment to another; publish workflows and hosted tools.
- **Delete:** delete rows from a Data API table; delete edge rules; remove custom
  domains, crons and preview environments; roll back or undo a release; abort a
  rollout; turn off a feature flag; cancel provisioning, jobs and command runs.
- **Send:** send a test message to a notification channel (such as Slack, email
  or a webhook); replay failed events so the app's code runs again on them; run
  a one-off command in an app; send a test request to a deployment to verify it.
- **Pay:** create managed PostgreSQL databases, storage buckets and custom
  domains, and change scaling, which can add usage charges to your Gregale bill;
  assign plans and monthly spend caps to your apps' API consumers.
- **Change access:** create or revoke API consumer keys; change edge rules and
  switch attack mode on or off, which changes who can reach an app; ask you for
  a secret value on a Gregale page (the agent never sees the value).

How changes stay under your control:

- Each change is reviewed as a plan first and applied with that plan's ID. A new
  deployment serves no traffic until it is promoted.
- Deletes, revoking access, plans and spend caps, and other risky changes can
  require your approval on a Gregale review page before they apply.
- The `deploy` skill asks you before rolling back production, deleting apps or
  changing environment variables.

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
