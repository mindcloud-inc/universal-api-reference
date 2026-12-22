# <img src="https://images.mindcloud.co/apps/icons/veedea-icon_1775684874101.jpeg" alt="Veedea logo" width="28" height="28"> Veedea: Universal API

Create video funnels and manage campaigns, leads, and purchases

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/veedea/latest
- **Category:** Communication / Video Communications
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://veedea.com
- **Vendor API docs:** https://veedea.com/api/doc

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Auth Token](actions/get-auth-token.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/veedea/actions/get-auth-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Auth Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Auth Token](actions/get-auth-token.md) | read | Retrieves an auth token from Veedea. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaigns](actions/list-campaigns.md) | read | Retrieves all campaign records from Veedea. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [List Leads](actions/list-leads.md) | read | Retrieves all lead records from Veedea. |

