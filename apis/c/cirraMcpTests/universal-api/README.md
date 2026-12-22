# Cirra MCP Tests - Do Not Delete: Universal API

Cirra MCP Tests - Do Not Delete through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cirraMcpTests/latest
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Pagination Cursor](actions/pagination-cursor.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cirraMcpTests/actions/pagination-cursor/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (4)

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Pagination Cursor](actions/pagination-cursor.md) | read |  |
| [Pagination Offset](actions/pagination-offset.md) | read |  |
| [Pagination Page 1 Index](actions/pagination-page-one-index.md) | read |  |
| [Pagination Page 0 Index](actions/pagination-page-zero-index.md) | read |  |

