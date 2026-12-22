# <img src="https://images.mindcloud.co/apps/icons/melo_1775249934325.png" alt="Melo logo" width="28" height="28"> Melo: Universal API

Melo provides real-estate data APIs for querying property listings, indicators, locations, saved searches, and webhook-driven events.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/melo/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.melo.io/status/
- **Vendor API docs:** https://docs.melo.io/api-reference/concepts

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Departments](actions/list-departments.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/melo/actions/list-departments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### City

| Action | Operation | Description |
| --- | --- | --- |
| [List Cities](actions/list-cities.md) | read | Retrieves cities from Melo matching the provided criteria. |

### Department

| Action | Operation | Description |
| --- | --- | --- |
| [List Departments](actions/list-departments.md) | read |  |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Search Locations](actions/search-locations.md) | read | Finds locations in Melo by search term. |

### Point Of Interest

| Action | Operation | Description |
| --- | --- | --- |
| [List Points of Interest](actions/list-points-of-interest.md) | read | Retrieves points of interest from Melo near specific coordinates. |

### Search

| Action | Operation | Description |
| --- | --- | --- |
| [Create Search](actions/create-search.md) | create | Creates a new search in Melo. |
| [Delete Search](actions/delete-search.md) | delete | Deletes an existing search from Melo. |
| [Get Search](actions/get-search.md) | read | Retrieves details for an existing search from Melo. |
| [List Searches](actions/list-searches.md) | read | Retrieves existing searches from Melo matching the current criteria. |
| [Update Search](actions/update-search.md) | update | Updates an existing search in Melo. |

