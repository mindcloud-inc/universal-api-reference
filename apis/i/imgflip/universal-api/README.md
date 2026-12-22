# <img src="https://images.mindcloud.co/apps/icons/imgflip_1785426368457.png" alt="Imgflip logo" width="28" height="28"> Imgflip: Universal API

List popular Imgflip templates and create publicly accessible captioned images with a dedicated account.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/imgflip/latest
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://imgflip.com/
- **Vendor API docs:** https://imgflip.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Popular Memes](actions/list-popular-memes.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/imgflip/actions/list-popular-memes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Meme

| Action | Operation | Description |
| --- | --- | --- |
| [List Popular Memes](actions/list-popular-memes.md) | read |  |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [Caption Image](actions/caption-image.md) | create |  |

