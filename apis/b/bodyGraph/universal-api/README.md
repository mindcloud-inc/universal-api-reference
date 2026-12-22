# <img src="https://images.mindcloud.co/apps/icons/body-graph_1773839793798.png" alt="BodyGraph logo" width="28" height="28"> BodyGraph: Universal API

Generate Human Design and astrology chart data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bodyGraph/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bodygraph.com
- **Vendor API docs:** https://bodygraph.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Locations](actions/search-locations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bodyGraph/actions/search-locations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

## Actions (3)

### Astrology Chart

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Astrology Data](actions/generate-astrology-data.md) | read | Retrieves astrology chart data from BodyGraph. |

### Human Design Chart

| Action | Operation | Description |
| --- | --- | --- |
| [Generate HD Data](actions/generate-hd-data.md) | read | Retrieves Human Design chart data from BodyGraph. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Search Locations](actions/search-locations.md) | read | Finds locations in BodyGraph by search term. |

