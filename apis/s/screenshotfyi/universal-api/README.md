# <img src="https://images.mindcloud.co/apps/icons/screenshotfyi_1774558315343.png" alt="screenshot.fyi logo" width="28" height="28"> screenshot.fyi: Universal API

Capture premium-quality screenshots of public web pages with a single REST API call.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/screenshotfyi/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.screenshot.fyi/
- **Vendor API docs:** https://www.screenshot.fyi/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Take Screenshot](actions/take-screenshot.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/screenshotfyi/actions/take-screenshot/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

## Actions (1)

### Screenshot

| Action | Operation | Description |
| --- | --- | --- |
| [Take Screenshot](actions/take-screenshot.md) | read |  |

