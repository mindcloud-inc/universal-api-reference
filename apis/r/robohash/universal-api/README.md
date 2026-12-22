# <img src="https://images.mindcloud.co/apps/icons/robohash_1777545725229.png" alt="Robohash logo" width="28" height="28"> Robohash: Universal API

Robohash generates deterministic avatar images from text using a public URL-based HTTP service, with optional image format, size, robot set, background, Gravatar, and extension-handling parameters.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/robohash/latest
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://robohash.org/
- **Vendor API docs:** https://github.com/e1ven/Robohash

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Generate Image](actions/generate-image.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/robohash/actions/generate-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "user@example.com",
    "format": "png"
  }
}'
```

## Actions (1)

### Generated Image

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Image](actions/generate-image.md) | read |  |

