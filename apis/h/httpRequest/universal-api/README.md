# HTTP: Universal API

Make an HTTP(s) request to a given URL and handle the returned response.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/httpRequest/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor API docs:** https://www.cloudflare.com/learning/ddos/glossary/hypertext-transfer-protocol-http/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Send HTTP Request](actions/send-http-request.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/httpRequest/actions/send-http-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com/path?query=value",
    "method": "DELETE"
  }
}'
```

## Actions (1)

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Send HTTP Request](actions/send-http-request.md) | read | Sends an HTTP request to any URL. |

