# <img src="https://images.mindcloud.co/apps/icons/api-roulette-fallback-icon_1785423524838.png" alt="Cataas logo" width="28" height="28"> Cataas: Universal API

Retrieve random, tagged, and captioned cat media plus Cataas cat metadata and tags.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cataas/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cataas.com/
- **Vendor API docs:** https://cataas.com/doc.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Count Cats](actions/count-cats.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cataas/actions/count-cats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Cat

| Action | Operation | Description |
| --- | --- | --- |
| [List Cats](actions/list-cats.md) | read |  |

### Cat Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count Cats](actions/count-cats.md) | read |  |

### Cat Media

| Action | Operation | Description |
| --- | --- | --- |
| [Get Cat Media By ID](actions/get-cat-media-by-id.md) | read |  |
| [Get Cat Media By ID With Text](actions/get-cat-media-by-id-with-text.md) | read |  |
| [Get Random Cat Media](actions/get-random-cat-media.md) | read |  |
| [Get Random Cat Media By Tag](actions/get-random-cat-media-by-tag.md) | read |  |
| [Get Random Cat Media By Tag With Text](actions/get-random-cat-media-by-tag-with-text.md) | read |  |
| [Get Random Cat Media With Text](actions/get-random-cat-media-with-text.md) | read |  |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Cat Tags](actions/list-cat-tags.md) | read |  |

