# <img src="https://images.mindcloud.co/apps/icons/favicon-mcp-supermetrics-com-48x48_1777646854027.png" alt="SuperMCP logo" width="28" height="28"> SuperMCP: Universal API

Query live marketing, advertising, analytics, ecommerce, and CRM data from Supermetrics through SuperMCP.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/superMCP/latest
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://supermetrics.com
- **Vendor API docs:** https://mcp.supermetrics.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get User Info](actions/get-user-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/superMCP/actions/get-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Discover Accounts](actions/discover-accounts.md) | read |  |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Create Campaign](actions/create-campaign.md) | create |  |
| [Update Campaign](actions/update-campaign.md) | update |  |

### Campaign Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaign Resources](actions/get-campaign-resources.md) | read |  |

### Data Source

| Action | Operation | Description |
| --- | --- | --- |
| [Discover Data Sources](actions/discover-data-sources.md) | read |  |

### Date Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get Today](actions/get-today.md) | read |  |

### Documentation

| Action | Operation | Description |
| --- | --- | --- |
| [Get MCP Server Documentation](actions/get-mcp-server-documentation.md) | read |  |

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [Discover Fields](actions/discover-fields.md) | read |  |

### Health

| Action | Operation | Description |
| --- | --- | --- |
| [Health Check](actions/health-check.md) | read |  |

### Hub Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Get Supermetrics Hub Resource](actions/get-supermetrics-hub-resource.md) | read |  |

### Marketing Data Query

| Action | Operation | Description |
| --- | --- | --- |
| [Query Marketing Data](actions/query-marketing-data.md) | read |  |

### Query Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Async Query Results](actions/get-async-query-results.md) | read |  |

### Support Request

| Action | Operation | Description |
| --- | --- | --- |
| [Contact Supermetrics](actions/contact-supermetrics.md) | create |  |

### User Info

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Info](actions/get-user-info.md) | read |  |

