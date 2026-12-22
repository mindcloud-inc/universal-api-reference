# <img src="https://images.mindcloud.co/apps/icons/images_1775494208884.png" alt="nandbox logo" width="28" height="28"> nandbox: Universal API

Draft mixed-transport nandbox wrapper with token auth scaffolding, required server connection fields, and media download support. Websocket bot methods and media upload remain blocked on current platform transport and raw-body limitations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nandbox/latest
- **Category:** Communication / Team Messaging
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://nandbox.com/
- **Vendor API docs:** https://developer.nandbox.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Download Media File](actions/download-media-file.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nandbox/actions/download-media-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mediaId": "123456789.jpg"
  }
}'
```

## Actions (1)

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Download Media File](actions/download-media-file.md) | read | Retrieves a media file from nandbox by media ID. |

