# AI Agents (MCP)

Your tenant offers a [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server. AI agents such as Claude,
GitHub Copilot in Visual Studio Code or Cursor connect to it and look up the digital twins you have access to, so you
can ask questions about your twins in plain language without knowing the AAS API.

The MCP server only reads. Agents see exactly the twins and data you can read through the API, and they cannot
change anything.

## Connection details

| | |
| --- | --- |
| MCP URL | `https://{twinsphereTenantURL}/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.0 with twinsphere ID, see [below](#authentication) |

You find the MCP URL and the client ID of your tenant in the [Manage UI](management-ui.md): open your tenant, the
**AI agents** section on the overview shows both with a copy button.

## Tools

The tools speak about **twins** and their **aspects** rather than shells, submodels and elements.

- `twins_find(query, kind)` finds twins by what identifies an asset: the content of an ID link or QR code, a URN, a
  serial number, a part or article number, an order code, the twin's name, or another value from the twin's data. It
  returns up to 10 candidates, and `truncated` tells whether more may exist.
- `twins_get(id)` gives an overview of one twin: how it is identified, whether it describes a product type or a single
  instance, the twin of its type, which aspects it has, its identity data such as manufacturer and serial number,
  the number of documents, and its thumbnail. `id` is a twin ID or global asset ID, for example from `twins_find`.

The aspects of a twin are `identity`, `technical-data`, `documents`, `contacts`, `structure` and `carbon-footprint`.
Submodels that belong to none of them are listed with their name and semantic ID.

### Searching with `twins_find`

`query` is the text to search for, and `kind` says where to look:

| `kind` | Searches |
| --- | --- |
| `id` | Twin ID, global asset ID or, with a read role (see below), the specific asset IDs of the asset |
| `name` | Name of the twin; with a read role also names that contain `query` |
| `serial-number` | `SerialNumber` in the Digital Nameplate |
| `part-number` | `ProductArticleNumberOfManufacturer` in the Digital Nameplate |
| `order-code` | `OrderCodeOfManufacturer` in the Digital Nameplate |
| `value` | Any value in the twin's data, including text in any language |

Values must match exactly, including upper and lower case. Exact matches come first.

Searching the specific asset IDs with `id`, part of the name with `name`, and searching with `serial-number`,
`part-number`, `order-code` and `value` need a [role](management-roles.md) that lets you read all data of the tenant
(Tenant Global Reader or higher). If your access comes only from [access policies](cloud-abac.md), `twins_find` finds
twins by their exact ID, global asset ID or name, among those your policies let you read, and answers the other
kinds with an error that says so.

If a search finds nothing, search again with another `kind` that fits the value.

## Authentication

The MCP server accepts only access tokens issued for it. Tokens for the tenant API do not work on the MCP server,
and MCP tokens do not work on the tenant API. The API key of the tenant is not accepted.

### Users

AI agents that support OAuth sign you in with twinsphere ID when you add the server. They find the sign-in on
their own from the MCP URL. Because twinsphere ID does not register clients on the fly, the agent asks for a client
ID: enter the **client ID** shown in the Manage UI. Leave the client secret empty.

### Service accounts

Your own agents and automations use a [service account](id-service-accounts.md) and the client credentials flow,
with this scope:

```text
https://{twinsphereTenantURL}/mcp/.default
```

The service account response of the [Management API](management-api.md) lists this scope for every tenant as
service type `CloudTenantMcp`. Send the token as `Authorization: Bearer <token>` with every request to the MCP URL.
Tokens expire after about an hour, so request a new one in time, or let your MCP or OAuth library do it.

## Set up your AI agent

Replace `{mcpUrl}` and `{clientId}` with the values from the Manage UI.

### Claude (claude.ai, Claude Desktop)

1. Open **Settings > Connectors** and click **Add custom connector**. In a Team or Enterprise plan, an owner adds
   the connector for the organization.
2. Enter a name, for example `twinsphere`, and the MCP URL `{mcpUrl}`.
3. Open **Advanced settings** and enter `{clientId}` as **OAuth Client ID**. Leave **OAuth Client Secret** empty.
4. Click **Add**, then **Connect**, and sign in with twinsphere ID.

### Claude Code

```bash
claude mcp add --transport http twinsphere {mcpUrl} --client-id {clientId}
```

Start Claude Code, run `/mcp`, select `twinsphere` and sign in with twinsphere ID. Ask in plain language, for example
"Which twins have the serial number SN-4711?", or name a tool to call it directly, for example "Call twins_get for
this twin".

### Visual Studio Code (GitHub Copilot)

Add the server to `.vscode/mcp.json` in your workspace. To use it in every workspace, add it to your user
configuration instead: run **MCP: Open User Configuration** from the command palette. The file looks like this:

```json
{
  "servers": {
    "twinsphere": {
      "type": "http",
      "url": "https://{twinsphereTenantURL}/mcp"
    }
  }
}
```

The client ID does not go into the file, VS Code asks for it when it connects.

Click **Start** above the server. VS Code asks for a client ID: enter `{clientId}`. It then asks for a client
secret: leave it empty and press Enter. VS Code opens the sign-in page in your browser, where you sign in with
twinsphere ID. The tools are available in Copilot Chat in agent mode. Small models sometimes fail to call them; if
the agent does not use the tools, pick a larger model or select only `twinsphere` in the tool picker.

### Cursor

Add the server to `.cursor/mcp.json` in your project, or to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "twinsphere": {
      "url": "{mcpUrl}",
      "auth": {
        "CLIENT_ID": "{clientId}"
      }
    }
  }
}
```

Open **Settings > MCP**, click **Connect** next to `twinsphere` and sign in with twinsphere ID.

### Microsoft Copilot Studio

Copilot Studio is not supported yet.

## Limits

Agents tend to call tools in quick succession. Each user and service account can make up to 30 requests in a burst
and about one request every two seconds after that. Every request to the MCP URL counts, including the listing of
the tools. Further requests are answered with `429 Too Many Requests` and a `Retry-After` header that says when to
try again.

## IP allowlist

If your tenant has an [IP allowlist](cloud-ip-allowlist.md), it applies to the MCP server as well. Desktop and
command line agents such as Claude Code, VS Code and Cursor call from your own network. Agents that run in their
vendor's cloud call from the vendor's addresses, which you need to add to the allowlist. For claude.ai these are
`160.79.104.0/21` and `153.61.208.0/20`, see
[Anthropic's IP addresses](https://docs.anthropic.com/en/api/ip-addresses).
