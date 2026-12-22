# <img src="https://images.mindcloud.co/apps/icons/pexels-icon_1778274409113.png" alt="Pexels logo" width="28" height="28"> Pexels: Universal API

Search, browse, and retrieve Pexels stock photos, videos, and collections from the official Pexels API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pexels/latest
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.pexels.com
- **Vendor API docs:** https://www.pexels.com/api/documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Photos](actions/search-photos.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pexels/actions/search-photos/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Actions (9)

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [List Featured Collections](actions/list-featured-collections.md) | read | Retrieves featured collections available in Pexels. |
| [List My Collections](actions/list-my-collections.md) | read | Retrieves your saved collections from Pexels. |

### Collection Media

| Action | Operation | Description |
| --- | --- | --- |
| [List Collection Media](actions/list-collection-media.md) | read | Retrieves media from a Pexels collection. |

### Photo

| Action | Operation | Description |
| --- | --- | --- |
| [Get Photo](actions/get-photo.md) | read | Retrieves a photo from Pexels by ID. |
| [List Curated Photos](actions/list-curated-photos.md) | read | Retrieves curated photo results from Pexels. |
| [Search Photos](actions/search-photos.md) | read | Finds photos in Pexels by search query. |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [Get Video](actions/get-video.md) | read | Retrieves a video from Pexels by ID. |
| [List Popular Videos](actions/list-popular-videos.md) | read | Retrieves popular video results from Pexels. |
| [Search Videos](actions/search-videos.md) | read | Finds videos in Pexels by search query. |

