# <img src="https://images.mindcloud.co/apps/icons/h-ttpdogs_1785360528410.png" alt="HTTP Dogs logo" width="28" height="28"> HTTP Dogs: Universal API

Read HTTP status dog representations as JPEG, WebP, JXL, AVIF, or JSON.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hTTPDogs/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://http.dog/
- **Vendor API docs:** https://http.dog/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get HTTP Status Dog AVIF](actions/get-http-status-dog-avif.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hTTPDogs/actions/get-http-status-dog-avif/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "statusCode": 1
  }
}'
```

## Actions (5)

### Http Status Dog

| Action | Operation | Description |
| --- | --- | --- |
| [Get HTTP Status Dog AVIF](actions/get-http-status-dog-avif.md) | read |  |
| [Get HTTP Status Dog JPEG](actions/get-http-status-dog-jpeg.md) | read |  |
| [Get HTTP Status Dog JSON](actions/get-http-status-dog-json.md) | read |  |
| [Get HTTP Status Dog JXL](actions/get-http-status-dog-jxl.md) | read |  |
| [Get HTTP Status Dog WebP](actions/get-http-status-dog-webp.md) | read |  |

