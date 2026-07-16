# Fixdesk plugins

<p align="center">
  <img src="plugins/fixdesk/assets/logo.png" alt="Fix Coffee" width="180">
</p>

Public Codex and Claude plugin distribution for
[Fixdesk](https://support.fixcoffee.shop), Fix Coffee's agent-first help desk,
CRM, live chat, and support knowledge system.

This repository contains only the client-side plugin packages. The application,
customer data, infrastructure configuration, and backend source remain private.
The plugins connect to `https://mcp.fixcoffee.shop` through Cloudflare Access
Managed OAuth; no API key, bearer token, client ID, or client secret is bundled.

## Install

Codex:

```sh
codex plugin marketplace add codeyogi911/fixdesk-plugins
codex plugin add fixdesk@fix-coffee
```

Claude Code:

```sh
claude plugin marketplace add codeyogi911/fixdesk-plugins
claude plugin install fixdesk@fix-coffee
```

Start a new agent session after installation. On first use, the client opens a
browser for Fixdesk sign-in. Access is limited to identities allowed by Fix
Coffee's Cloudflare Access policy.

Verify the connection without changing data:

> Use Fixdesk to run `fixdesk_whoami`, `fixdesk_health`, and
> `fixdesk_work_queue`. Do not mutate anything.

Success means all three calls return and `fixdesk_whoami` attributes the session
to the teammate who signed in.

## Package layout

- `.agents/plugins/marketplace.json` — Codex marketplace catalog.
- `.claude-plugin/marketplace.json` — Claude marketplace catalog.
- `plugins/fixdesk/.codex-plugin/plugin.json` — Codex manifest.
- `plugins/fixdesk/.claude-plugin/plugin.json` — Claude manifest.
- `plugins/fixdesk/.mcp.json` — production MCP connection.
- `plugins/fixdesk/skills/fixdesk-operations/SKILL.md` — shared operating and
  mutation-safety workflow.

See [the plugin guide](plugins/fixdesk/README.md) for client behavior and
[PUBLISHING.md](PUBLISHING.md) for the distinction between this installable
marketplace and the reviewed OpenAI and Anthropic directories.

## Public links

- Support: https://support.fixcoffee.shop
- Store: https://fixcoffee.shop
- Privacy: https://fixcoffee.shop/policies/privacy-policy
- Terms: https://fixcoffee.shop/policies/terms-of-service
- Contact: support@fixcoffee.in
