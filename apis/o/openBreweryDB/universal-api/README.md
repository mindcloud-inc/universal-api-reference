# <img src="https://images.mindcloud.co/apps/icons/favicon-openbrewerydb-org-48x48_1777643279184.png" alt="Open Brewery DB logo" width="28" height="28"> Open Brewery DB: Universal API

Open Brewery DB is a free public dataset and REST API for brewery, cidery, brewpub, and bottleshop information.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/openBreweryDB/latest
- **Category:** IT Operations / Database
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://openbrewerydb.org/
- **Vendor API docs:** https://openbrewerydb.org/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Breweries](actions/list-breweries.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openBreweryDB/actions/list-breweries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (5)

### Brewery

| Action | Operation | Description |
| --- | --- | --- |
| [Get Brewery](actions/get-brewery.md) | read | Retrieves a brewery from Open Brewery DB. |
| [List Breweries](actions/list-breweries.md) | read | Retrieves breweries from Open Brewery DB. |
| [List Random Breweries](actions/list-random-breweries.md) | read | Retrieves random breweries from Open Brewery DB. |
| [Search Breweries](actions/search-breweries.md) | read | Finds breweries in Open Brewery DB by search term. |

### Brewery Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Brewery Metadata](actions/get-brewery-metadata.md) | read | Retrieves brewery metadata from Open Brewery DB. |

