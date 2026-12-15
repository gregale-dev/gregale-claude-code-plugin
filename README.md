# Gregale for Claude Code

Use Gregale to deploy a backend, check a specific release or investigate a
failing request. The plugin connects Claude Code to Gregale's hosted MCP
server and provides two skills.

- **Deploy** reviews a proposed release, checks the resulting app and helps
  you roll back to a working deployment.
- **Diagnose** uses health checks, error groups, logs and request timelines
  to explain a failure or a change in latency. It starts with read-only checks.

For example, ask “Why did the checkout API start returning errors after
the last release?” or “Show me what would change if I deployed this project
to staging. Wait for my approval.”

## Connect your account

Sign in to Gregale in your browser when Claude asks to connect. OAuth lets
you choose which apps Claude can reach and which tools it can use. Start
with **Inspect only** to read app status, deployments, metrics, logs,
errors and documentation. Choose **Deploy and manage apps** for changes.
For request timelines, allow diagnostic access for the specific app.
The **Diagnose and recover** toolset adds latency and regression tools.
Selecting a toolset does not grant extra permissions. You can revoke the
connection in Gregale.

## What the MCP server's tools can do

Depending on your permissions, tools on the connected server can do more
than the two skills described above.

- **Publish.** Deploy source files, repositories or container images, move
  traffic to a release, roll out services or workers, promote an environment,
  and publish workflows or hosted tools.
- **Delete.** Delete rows in Data API tables, remove edge rules, custom
  domains, schedules or preview environments, and cancel jobs or provisioning.
  Tools can also abort rollouts, undo changes and roll back releases.
- **Send.** Send test messages to notification channels, including email,
  Slack and webhooks. Replay events, trigger work in an app or send a test
  request to verify a deployment. These actions can trigger external effects.
- **Pay.** Provision databases, storage buckets and custom domains, or
  change scaling. These actions can add usage charges to your bill. Tools
  can also assign plans and monthly spending caps to your API consumers.
- **Change access.** Create or revoke API consumer keys, change edge rules,
  adjust attack protection, or request a secret through a private Gregale page.

## How releases stay under your control

The deploy skill reviews the account, target, source and traffic changes
before applying a plan. The first deployment can serve traffic immediately.
An update to a serving app can be staged at zero traffic until promotion.
Gregale may require separate approval on a review page. The skill asks
before a production rollback, deletion of an app or change to environment
variables.

## What data is shared

The plugin contains two sets of instructions and a connection to
[Gregale's hosted MCP server](https://api.gregale.dev/mcp). It bundles no
local executable. When Claude calls a tool, it sends the arguments to
Gregale over HTTPS. These can include app names, release identifiers,
request filters and source files you authorize for deployment.

Gregale returns results to your Claude session. Results can include logs,
error messages, deployment details and a sample of an app response. Use a
private Gregale page to supply secrets. Never paste them into the chat.
Deployed code can read secrets made available to the app.
An action you request, such as a test notification, can send data to a
destination you configured.

[Gregale privacy policy](https://gregale.dev/privacy) ·
[Deployment guide](https://gregale.dev/articles/claude-code-deploy-production-safely) ·
[Production approvals](https://gregale.dev/articles/ai-agent-production-approval)

## License

[Apache License 2.0](./LICENSE)
