# Installing the Vulnpocalypse MCP server

Vulnpocalypse is a hosted remote MCP server. There is nothing to download, build or run locally for the MCP server.

1. Add a remote MCP server named `vulnpocalypse` with:
   - URL: `https://vulnpocalypse.ch/mcp`
   - Transport: Streamable HTTP
   A client that supports OAuth opens Vulnpocalypse on first use: the user logs in (or creates a free account) and
   clicks Allow.
2. A client without OAuth uses an API key of scope api. Ask the user for the key (keys are on
   https://vulnpocalypse.ch/dashboard/keys) and add the server with:
   - URL: `https://vulnpocalypse.ch/api/v1/mcp`
   - Header: `Authorization: Bearer <the key>` (or `X-API-Key: <the key>`)
3. Check the connection by calling the tool `get_results` without arguments. It lists the servers and domains of
   the account.

Do not write the key into files that are shared or committed; use an environment variable or the secret store of
the client where it has one.

To install the collector on a server, call `install_collector` with the host name of the server, show the user the command
it returns, and run it on that server only after the user agrees.
