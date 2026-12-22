# <img src="https://images.mindcloud.co/apps/icons/ygy_1775573472085.png" alt="y.gy logo" width="28" height="28"> y.gy: Universal API

Create, manage, and organize short links and tags

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ygy/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://y.gy
- **Vendor API docs:** https://app.y.gy/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Links](actions/list-links.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ygy/actions/list-links/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (8)

### Link

| Action | Operation | Description |
| --- | --- | --- |
| [Create Short Link](actions/create-short-link.md) | create | Creates a new short link in y.gy. |
| [Delete Short Link](actions/delete-short-link.md) | delete | Deletes an existing short link from y.gy. |
| [Get Short Link](actions/get-short-link.md) | read | Retrieves a short link from y.gy. |
| [List Links](actions/list-links.md) | read | Retrieves short links from y.gy. |
| [Update Short Link](actions/update-short-link.md) | update | Updates an existing short link in y.gy. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a new tag in y.gy. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes an existing tag from y.gy. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from y.gy. |

