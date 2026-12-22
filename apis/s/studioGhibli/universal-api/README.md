# <img src="https://images.mindcloud.co/apps/icons/api-roulette-fallback-icon_1785423690162.png" alt="Studio Ghibli logo" width="28" height="28"> Studio Ghibli: Universal API

Studio Ghibli through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/studioGhibli/latest
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Film by ID](actions/get-film-by-id.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/studioGhibli/actions/get-film-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

## Actions (10)

### Film

| Action | Operation | Description |
| --- | --- | --- |
| [Get Film by ID](actions/get-film-by-id.md) | read |  |
| [List Films](actions/list-films.md) | read |  |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Get Location by ID](actions/get-location-by-id.md) | read |  |
| [List Locations](actions/list-locations.md) | read |  |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Get Person by ID](actions/get-person-by-id.md) | read |  |
| [List People](actions/list-people.md) | read |  |

### Species

| Action | Operation | Description |
| --- | --- | --- |
| [Get Species by ID](actions/get-species-by-id.md) | read |  |
| [List Species](actions/list-species.md) | read |  |

### Vehicle

| Action | Operation | Description |
| --- | --- | --- |
| [Get Vehicle by ID](actions/get-vehicle-by-id.md) | read |  |
| [List Vehicles](actions/list-vehicles.md) | read |  |

