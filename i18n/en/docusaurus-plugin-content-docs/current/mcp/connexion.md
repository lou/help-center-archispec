---
sidebar_position: 1
title: Connection
---

# Connect ChatGPT or Claude to Archispec

Archispec’s **MCP** (Model Context Protocol) server lets an AI assistant act on your account: browse projects and create products from chat, with your approval.

Product page: [archispec.fr/en/mcp](https://archispec.fr/en/mcp).

## Requirements

- A verified [Archispec account](https://archispec.fr) linked to a company
- ChatGPT (custom MCP connector) or Claude.ai / Claude Desktop
- MCP server URL: `https://archispec.fr/mcp`

## Connect ChatGPT

1. Open ChatGPT **Connectors** / **MCP** settings
2. Add a remote server with URL `https://archispec.fr/mcp`
3. Complete OAuth: Archispec sign-in, then the consent page
4. In a new chat, enable the Archispec connector and ask e.g. to list your projects

## Connect Claude

1. In Claude.ai or Claude Desktop, add a custom MCP connector
2. Use the same URL: `https://archispec.fr/mcp`
3. Authorize on Archispec (sign-in + consent)
4. Test with a simple prompt (“list my Archispec projects”)

## Permissions

On first connect, Archispec shows the requested permissions (account, browse, create products, stay signed in). You can **Allow** or **Deny**.

The assistant only acts within your company, as your user.

## Revoke access

To disconnect:

1. Disable or remove the MCP server in ChatGPT / Claude
2. On the next connect, Archispec will ask for consent again if the previous consent was cleared server-side

If unsure, contact Archispec support.

## Common issues

### The consent page does not appear

You may already have granted consent. Disconnect the connector in the assistant, then reconnect to go through consent again.

### The assistant does not see the tools

Reload the connector (new chat, or MCP reconnect). The URL must be exactly `https://archispec.fr/mcp` over HTTPS.

### Next

Once connected, see [Usage](/mcp/utilisation).
