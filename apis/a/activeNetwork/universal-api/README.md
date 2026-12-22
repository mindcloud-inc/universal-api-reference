# <img src="https://images.mindcloud.co/apps/icons/active-network_1775567993778.png" alt="Active Network logo" width="28" height="28"> Active Network: Universal API

Find events, races, camps, and classes on ACTIVE

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/activeNetwork/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.active.com
- **Vendor API docs:** https://developer.active.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Assets](actions/search-assets.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/activeNetwork/actions/search-assets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (9)

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Asset By Exact Name](actions/get-asset-by-exact-name.md) | read | Retrieves an asset by exact name in Active Network. |
| [Get Asset By Guid](actions/get-asset-by-guid.md) | read | Retrieves an asset by GUID in Active Network. |
| [Get Campground Details](actions/get-campground-details.md) | read | Retrieves campground details in Active Network. |
| [Search Assets](actions/search-assets.md) | read | Finds activity assets in Active Network. |
| [Search Campgrounds](actions/search-campgrounds.md) | read | Finds campgrounds in Active Network. |
| [Search Campsites](actions/search-campsites.md) | read | Finds campsites in Active Network. |
| [Search Kids Assets](actions/search-kids-assets.md) | read | Finds kids activity assets in Active Network. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Activity Categories](actions/list-activity-categories.md) | read | Finds activity categories in Active Network. |

### Tags

| Action | Operation | Description |
| --- | --- | --- |
| [List Activity Topics](actions/list-activity-topics.md) | read | Finds activity topics in Active Network. |

