# <img src="https://images.mindcloud.co/apps/icons/placecats_1785420656809.png" alt="Placecats logo" width="28" height="28"> Placecats: Universal API

Read public random, named, and grayscale cat placeholder images with documented dimensions, fit, and position options.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/placecats/latest
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://placecats.com/
- **Vendor API docs:** https://placecats.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Grayscale Cat Placeholder](actions/get-grayscale-cat-placeholder.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/placecats/actions/get-grayscale-cat-placeholder/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "width": 1,
    "height": 1
  }
}'
```

## Actions (3)

### Cat Placeholder Media

| Action | Operation | Description |
| --- | --- | --- |
| [Get Grayscale Cat Placeholder](actions/get-grayscale-cat-placeholder.md) | read |  |
| [Get Random Cat Placeholder](actions/get-random-cat-placeholder.md) | read |  |
| [Get Specific Cat Placeholder](actions/get-specific-cat-placeholder.md) | read |  |

