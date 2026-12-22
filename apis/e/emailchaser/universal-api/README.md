# <img src="https://images.mindcloud.co/apps/icons/favicon-run-emailchaser-com-48x48-1_1776265724770.png" alt="Emailchaser logo" width="28" height="28"> Emailchaser: Universal API

Manage campaigns and leads with Emailchaser

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/emailchaser/latest
- **Category:** Marketing
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.emailchaser.com
- **Vendor API docs:** https://run.emailchaser.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Campaigns](actions/list-campaigns.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emailchaser/actions/list-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [List Campaigns](actions/list-campaigns.md) | read |  |

