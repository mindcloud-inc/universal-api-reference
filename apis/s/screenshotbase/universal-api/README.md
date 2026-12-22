# <img src="https://images.mindcloud.co/apps/icons/screenshotbase_1774389590902.png" alt="Screenshotbase logo" width="28" height="28"> Screenshotbase: Universal API

Render websites and capture screenshots with Screenshotbase

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/screenshotbase/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://screenshotbase.com
- **Vendor API docs:** https://screenshotbase.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check API Status](actions/check-api-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/screenshotbase/actions/check-api-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Quota Status

| Action | Operation | Description |
| --- | --- | --- |
| [Check API Status](actions/check-api-status.md) | read | Retrieves current quota status from Screenshotbase. |

### Screenshot

| Action | Operation | Description |
| --- | --- | --- |
| [Take Website Screenshot](actions/take-website-screenshot.md) | create | Captures a website screenshot with Screenshotbase. |

