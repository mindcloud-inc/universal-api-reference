# <img src="https://images.mindcloud.co/apps/icons/dropmark_1776177978003.png" alt="Dropmark logo" width="28" height="28"> Dropmark: Universal API

Read-only wrapper for the Dropmark Feed API, covering activity feeds and collection exports for a specific Dropmark subdomain.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dropmark/latest
- **Category:** Content & Files / Storage
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.dropmark.com
- **Vendor API docs:** https://support.dropmark.com/article/96-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Activity](actions/get-activity.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dropmark/actions/get-activity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Get Activity](actions/get-activity.md) | read |  |

### Activity Feed

| Action | Operation | Description |
| --- | --- | --- |
| [Get Activity Feed](actions/get-activity-feed.md) | read |  |

### Activity Rss

| Action | Operation | Description |
| --- | --- | --- |
| [Get Activity RSS](actions/get-activity-rss.md) | read |  |

### Activity Xml

| Action | Operation | Description |
| --- | --- | --- |
| [Get Activity XML](actions/get-activity-xml.md) | read |  |

### Collection

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collection](actions/get-collection.md) | read |  |

### Collection Csv

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collection CSV](actions/get-collection-csv.md) | read |  |

### Collection Export

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collection Export](actions/get-collection-export.md) | read |  |

### Collection Pls

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collection PLS](actions/get-collection-pls.md) | read |  |

### Collection Rss

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collection RSS](actions/get-collection-rss.md) | read |  |

### Collection Xml

| Action | Operation | Description |
| --- | --- | --- |
| [Get Collection XML](actions/get-collection-xml.md) | read |  |

