# <img src="https://images.mindcloud.co/apps/icons/refuge-restrooms_1777487325242.png" alt="Refuge Restrooms logo" width="28" height="28"> Refuge Restrooms: Universal API

Official open-source restroom finder for safe, accessible, and unisex restroom records from Refuge Restrooms.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/refugeRestrooms/latest
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.refugerestrooms.org
- **Vendor API docs:** https://www.refugerestrooms.org/api/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Restrooms](actions/list-restrooms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/refugeRestrooms/actions/list-restrooms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (4)

### Restroom

| Action | Operation | Description |
| --- | --- | --- |
| [List Restrooms](actions/list-restrooms.md) | read |  |
| [Search Restrooms](actions/search-restrooms.md) | read |  |
| [Search Restrooms by Date](actions/search-restrooms-by-date.md) | read |  |
| [Search Restrooms by Location](actions/search-restrooms-by-location.md) | read |  |

