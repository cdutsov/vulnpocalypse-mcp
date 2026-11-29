# Vulnpocalypse MCP server

<img src="logo.png" alt="Vulnpocalypse" width="96" align="right">

A hosted security audit for self-managed Linux servers, with an MCP server. AI assistants connected to it install
the Vulnpocalypse collector on a server, run the checks and read the findings of each server, each with the command
that fixes it.

The collector sends the package lists of the host, of the images of the running containers and of app directories,
and the results of local checks (SSH, updates, firewall, Docker, accounts), once a day. Vulnpocalypse matches the
packages against vulnerability databases (CVE List, CISA KEV, EPSS, the Trivy databases) and ranks the findings,
known exploited first.

This repository holds the documentation and the registry entry of the hosted server at
`https://vulnpocalypse.ch/mcp` (sign-in) and `https://vulnpocalypse.ch/api/v1/mcp` (API key). The MCP server
itself does not need an install. The source of the collector is in
[cdutsov/vulnpocalypse-collector](https://github.com/cdutsov/vulnpocalypse-collector) (Apache-2.0).

- Website: https://vulnpocalypse.ch
- Setup guide: https://vulnpocalypse.ch/guides/mcp-server
- Docs: https://vulnpocalypse.ch/docs#mcp
- Official MCP Registry: `ch.vulnpocalypse/vulnpocalypse`
- Glama: https://glama.ai/mcp/connectors/ch.vulnpocalypse/vulnpocalypse

## Setup

Claude, ChatGPT and Claude Code take `https://vulnpocalypse.ch/mcp` as a remote MCP server, then open
Vulnpocalypse for you to log in (OAuth) and click **Allow**. You can create a free account on that page. The app
gets a key of its own, which the keys page of the dashboard lists as a connected app.

Transport: Streamable HTTP. Protocol versions 2026-07-28 and 2025-03-26 to 2025-11-25.

### Claude (web, desktop and mobile apps)

Customize → Connectors → **+** → **Add custom connector**. Name: `Vulnpocalypse`. URL:
`https://vulnpocalypse.ch/mcp`. Then **Connect**, log in and click **Allow**.

### ChatGPT

Open chatgpt.com/plugins, select **+** and **Add custom MCP server**. Under Connection, the URL
`https://vulnpocalypse.ch/mcp`; authentication **OAuth**. Select **Create as a plugin**, log in and click
**Allow**. Your ChatGPT plan or workspace has to allow custom MCP servers.

### Claude Code

```sh
claude mcp add --transport http --scope user vulnpocalypse https://vulnpocalypse.ch/mcp
```

Then type `/mcp`, select vulnpocalypse and sign in in the browser.

### Cursor

Cursor uses an API key of scope api (create one at https://vulnpocalypse.ch/dashboard/keys) at
`https://vulnpocalypse.ch/api/v1/mcp`. In `~/.cursor/mcp.json`, with the key in the environment variable
`VULNPOCALYPSE_API_KEY`:

```json
{
  "mcpServers": {
    "vulnpocalypse": {
      "url": "https://vulnpocalypse.ch/api/v1/mcp",
      "headers": { "Authorization": "Bearer ${env:VULNPOCALYPSE_API_KEY}" }
    }
  }
}
```

### Other clients

Clients without OAuth send a key of scope api to `https://vulnpocalypse.ch/api/v1/mcp` in
`Authorization: Bearer <key>` or `X-API-Key: <key>`. On that URL the tool list loads without a key. Create a
separate key for each assistant, so that you can revoke it on its own.

### As an Agent Plugin

`mcp.json` in this repository points to `https://vulnpocalypse.ch/mcp`.

## Tools

| Tool | Arguments | Answer |
|---|---|---|
| `install_collector` | `server_name`, `mode` (docker or binary), `paths`, `images` | the command that downloads `install.sh`, checks its SHA-256 sum and runs it with a collector key on standard input |
| `run_checks` | `server` or `domain` | for a server, the command that runs the collector now; for a verified domain, the TLS, HTTP and DNS checks start on the service |
| `get_results` | none, `server` or `domain`; `severity`, `kev`, `fixable`, `place`, `limit`, `offset` | the servers and domains of the account, or the fix commands, failing checks and findings of one server, or the check results of a domain. Findings come known exploited first; within a rank, code on a public port first. Each finding says where its code runs (`runs`: public, local, setuid, running, idle) and names the units to restart when its fixed package is installed and the old files still run (`restart`) |

The tools do not reach your servers. `install_collector` and `run_checks` answer with commands that the assistant runs
in its own shell after you approve them, or shows to you.

## Example questions

- "Install Vulnpocalypse on this server and tell me what it finds."
- "Which of my servers have known exploited vulnerabilities?"
- "What should I update first on web-1?"
- "Show the failing checks of web-1 and how to fix each one."
- "Run the checks of example.com."

## What the assistant can do

With a sign-in or a key of scope api, the assistant reads the servers, findings, check results and domains of the
account, makes the collector key named MCP for `install_collector`, and starts the checks of verified domains. It cannot
change the plan, delete a server, accept a finding or change alerts. A password change, or "log out all other
sessions" on the account page, also logs out the connected apps.

## Plans

The MCP server works on every plan. The Free plan covers one server: https://vulnpocalypse.ch/pricing.
