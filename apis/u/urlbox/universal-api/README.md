# <img src="https://images.mindcloud.co/apps/icons/urlbox_1774038977196.png" alt="Urlbox logo" width="28" height="28"> Urlbox: Universal API

Capture website screenshots, PDFs, videos, metadata, and HTML

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/urlbox/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://urlbox.com
- **Vendor API docs:** https://urlbox.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Render Status](actions/check-render-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/urlbox/actions/check-render-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "renderId": "250ea007-552c-4555-ba2b-ef1c73e18be2"
  }
}'
```

## Actions (3)

### Render

| Action | Operation | Description |
| --- | --- | --- |
| [Check Render Status](actions/check-render-status.md) | read | Retrieves the status of a render from Urlbox. |
| [Create Asynchronous Render](actions/create-asynchronous-render.md) | create | Creates an asynchronous render in Urlbox. |
| [Create Synchronous Render](actions/create-synchronous-render.md) | create | Creates a synchronous render in Urlbox. |

