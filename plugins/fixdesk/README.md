# Fixdesk plugin

This package gives Codex and Claude the same Fixdesk operating playbook and
connects them to the production MCP endpoint at
`https://mcp.fixcoffee.shop`. Authentication is handled by Cloudflare Access
Managed OAuth; the plugin contains no API key, bearer token, client ID, or
client secret.

## Install from the repository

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

The distribution repository is public. The Fixdesk application and backend
remain in a separate private repository.

## Verify the installation

Start a new agent session and ask:

> Use Fixdesk to run `fixdesk_whoami`, `fixdesk_health`, and
> `fixdesk_work_queue`. Do not mutate anything.

The first use should open Cloudflare Access in a browser. Sign in with an email
allowed by the Fixdesk Access policy. Success means all three calls return and
`fixdesk_whoami` attributes the session to the signed-in teammate.

Managed OAuth must continue to allow dynamic registration for both hosted
Claude's `https://claude.ai/api/mcp/auth_callback` and the loopback callbacks
used by Codex and Claude Code.

## Publication surfaces

- Codex discovers the package through `.agents/plugins/marketplace.json` and
  `.codex-plugin/plugin.json`.
- Claude discovers the package through `.claude-plugin/marketplace.json` and
  `plugins/fixdesk/.claude-plugin/plugin.json`.
- The Claude Connectors Directory is a separate submission for the remote MCP
  endpoint. Use `https://support.fixcoffee.shop/plugin-logo.png` for the square
  mark and `https://support.fixcoffee.shop/logo.png` for the full lockup.

Public marketplace distribution and official directory review are separate.
Complete an end-to-end OAuth login and one safe read through each target client
before submitting the plugin or connector to a reviewed directory.
