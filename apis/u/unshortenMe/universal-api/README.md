# Unshorten.Me: Universal API

Unshorten.Me resolves shortened links to their final destination URL.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/unshortenMe/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://unshorten.me
- **Vendor API docs:** https://unshorten.me/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Unshorten URL](actions/unshorten-url.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unshortenMe/actions/unshorten-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://bit.ly/3DKWm5t"
  }
}'
```

## Actions (1)

### Url Resolution

| Action | Operation | Description |
| --- | --- | --- |
| [Unshorten URL](actions/unshorten-url.md) | read | Retrieves an unshortened destination URL from Unshorten.Me. |

