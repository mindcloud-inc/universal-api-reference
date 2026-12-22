# <img src="https://images.mindcloud.co/apps/icons/budgetsai_1776279829658.png" alt="Budgets.ai logo" width="28" height="28"> Budgets.ai: Universal API

Lead generation and outbound sales platform covering enrichment, email discovery, campaigns, and email verification.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/budgetsai/latest
- **Category:** Marketing
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://crm.budgets.ai
- **Vendor API docs:** https://crm.budgets.ai/dashboard/api-center/incoming

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Campaigns](actions/list-campaigns.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/budgetsai/actions/list-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "state": "all"
  }
}'
```

## Actions (1)

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaigns](actions/list-campaigns.md) | read |  |

