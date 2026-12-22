# <img src="https://images.mindcloud.co/apps/icons/octanist_1774449927969.png" alt="Octanist logo" width="28" height="28"> Octanist: Universal API

Access Octanist leads, conversion stats, ad spend reports, and API health checks from Octanist's public API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/octanist/latest
- **Category:** Marketing
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://octanist.com
- **Vendor API docs:** https://octanist.com/docs/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check API Key](actions/check-api-key.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/octanist/actions/check-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ad Spend](actions/get-ad-spend.md) | read | Retrieves ad spend data from Octanist. |
| [Get Stats](actions/get-stats.md) | read | Retrieves dashboard statistics from Octanist. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead](actions/create-lead.md) | create | Creates a new lead in Octanist. |
| [Get Lead by ID](actions/get-lead-by-id.md) | read | Retrieves a lead by ID from Octanist. |
| [List Leads](actions/list-leads.md) | read | Retrieves leads from Octanist. |
| [Update Lead](actions/update-lead.md) | update | Updates an existing lead in Octanist. |

### Utility

| Action | Operation | Description |
| --- | --- | --- |
| [Check API Key](actions/check-api-key.md) | read | Checks whether an Octanist API key is valid. |

