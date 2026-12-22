# <img src="https://images.mindcloud.co/apps/icons/brief_1775139591994.png" alt="Brief logo" width="28" height="28"> Brief: Universal API

Brief is an AI product-context platform that connects product, engineering, and customer tools so teams and coding agents can retrieve decisions, docs, signals, and strategic context.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/brief/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://briefhq.ai/
- **Vendor API docs:** https://briefhq.ai/docs/mcp-setup/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Call MCP Tool](actions/call-mcp-tool.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brief/actions/call-mcp-tool/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "tool-call",
    "mcpSessionId": "string",
    "params.name": "Ava Chen"
  }
}'
```

## Actions (3)

### Mcp

| Action | Operation | Description |
| --- | --- | --- |
| [Call MCP Tool](actions/call-mcp-tool.md) | read | Calls an MCP tool in Brief by name. |
| [Initialize MCP Session](actions/initialize-mcp-session.md) | create | Creates an MCP session in Brief. |
| [List MCP Tools](actions/list-mcp-tools.md) | read | Retrieves available MCP tools from Brief. |

