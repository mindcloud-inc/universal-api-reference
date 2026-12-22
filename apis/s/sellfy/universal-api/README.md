# <img src="https://images.mindcloud.co/apps/icons/sellfy_1773929864613.png" alt="Sellfy logo" width="28" height="28"> Sellfy: Universal API

Embed Sellfy stores and products on your website

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sellfy/latest
- **Category:** Commerce
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sellfy.com
- **Vendor API docs:** https://docs.sellfy.com/article/348-oembed

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get oEmbed](actions/get-oembed.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sellfy/actions/get-oembed/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://demo.sellfy.store/p/bottle-mockup/"
  }
}'
```

## Actions (1)

### Embed

| Action | Operation | Description |
| --- | --- | --- |
| [Get oEmbed](actions/get-oembed.md) | read | Retrieves oEmbed data from Sellfy for a store or product URL. |

