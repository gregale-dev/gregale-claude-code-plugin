# Gregale for Claude Code

Use Gregale to deploy a backend, check a specific release or investigate a
failing request. The plugin connects Claude Code to Gregale's hosted MCP
server and provides two skills.

- **Deploy** reviews a proposed release, checks the resulting app and helps
  you roll back to a working deployment.
- **Diagnose** uses health checks, error groups, logs and request timelines
  to explain a failure or a change in latency. It starts with read-only checks.

## Install the plugin

[Open Gregale in the Claude directory](https://claude.ai/plugins/id/aabb57ff-2d04-464a-8bb4-dc628bb4d365%40anthropic-plugin-directory?via=directory)
and select **Add**. Or, in Claude Code 2.1.275 or later, run this command
once in your session.

```text
/plugin install gregale --marketplace gregale-dev/gregale-claude-code-plugin
```

Choose one installation method. The hosted plugin works without the Gregale
CLI. If the commands do not appear, run `/reload-plugins` or restart Claude
Code. If you already use the older CLI-based plugin, check the Installed
tab in `/plugin` and disable the older copy before enabling the hosted one.
Keep any CLI setup you use for other tasks.

## Connect your account

Open `/mcp` in Claude Code, select Gregale and sign in through your browser.
OAuth lets you choose which apps Claude can reach and what it can do. Start
with **Inspect only** for a single app. For request timelines, grant
diagnostic access to that app. The **Diagnose and recover** toolset adds
latency and regression tools. Selecting a toolset does not grant extra
permissions. You can revoke the connection in Gregale.

## Try a read-only check

Replace `my-api` with an app you can inspect. Include the project and
environment if the name is ambiguous.

```text
/gregale:diagnose Which release is serving my-api? Check its health without changing anything.
```

Expect the serving release and its health, or an explanation of which
evidence is missing. A staged release at 0% traffic is separate from the
one serving users.

If you have no app yet, open a project in Claude Code and ask for a local
review first.

```text
/gregale:deploy Review this project's start command and port locally. Do not upload files or deploy.
```

When you are ready to deploy, choose **Deploy and manage apps** in Gregale
and review the target and files before approving any upload. A first
deployment can serve immediately. [Follow the FastAPI walkthrough](https://gregale.dev/integrations/claude-code)
to try a staged update and verify its response before moving traffic.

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
