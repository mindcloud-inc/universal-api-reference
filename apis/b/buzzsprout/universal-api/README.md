# <img src="https://images.mindcloud.co/apps/icons/buzzsprout_1776255959219.png" alt="Buzzsprout logo" width="28" height="28"> Buzzsprout: Universal API

Manage Buzzsprout podcasts and episodes

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/buzzsprout/latest
- **Category:** Website & App Building / CMS
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.buzzsprout.com
- **Vendor API docs:** https://github.com/buzzsprout/buzzsprout-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Podcasts](actions/list-podcasts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/buzzsprout/actions/list-podcasts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Podcast

| Action | Operation | Description |
| --- | --- | --- |
| [List Podcasts](actions/list-podcasts.md) | read | Retrieves podcasts from Buzzsprout. |

