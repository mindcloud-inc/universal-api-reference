# <img src="https://images.mindcloud.co/apps/icons/vadivelu-httpcodes_1785358330080.png" alt="Vadivelu HTTP codes logo" width="28" height="28"> Vadivelu HTTP codes: Universal API

Retrieve Vadivelu fan-project images for documented HTTP status codes.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vadiveluHTTPCodes/latest
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://vadivelu.anoram.com/
- **Vendor API docs:** https://vadivelu.anoram.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get GIF Status Code Image](actions/get-gif-status-code-image.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vadiveluHTTPCodes/actions/get-gif-status-code-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "statusCode": "0"
  }
}'
```

## Actions (2)

### Http Status Code Image

| Action | Operation | Description |
| --- | --- | --- |
| [Get GIF Status Code Image](actions/get-gif-status-code-image.md) | read |  |
| [Get JPG Status Code Image](actions/get-jpg-status-code-image.md) | read |  |

