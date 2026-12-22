# <img src="https://images.mindcloud.co/apps/icons/builderio_1776262560392.png" alt="Builder.io logo" width="28" height="28"> Builder.io: Universal API

Manage Builder content, models, assets, and spaces

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/builderio/latest
- **Category:** Website & App Building / CMS
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.builder.io/
- **Vendor API docs:** https://www.builder.io/c/docs/api-intro

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Models](actions/list-models.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/builderio/actions/list-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Models

| Action | Operation | Description |
| --- | --- | --- |
| [List Models](actions/list-models.md) | read | Retrieves content models from Builder.io Admin API. |

