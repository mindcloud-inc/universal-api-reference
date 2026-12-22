# <img src="https://images.mindcloud.co/apps/icons/s-wapi_1785363209002.png" alt="SWAPI logo" width="28" height="28"> SWAPI: Universal API

Retrieve Star Wars reference data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sWAPI/latest
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://swapi.dev/
- **Vendor API docs:** https://swapi.dev/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Film](actions/get-film.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sWAPI/actions/get-film/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

## Actions (12)

### Films

| Action | Operation | Description |
| --- | --- | --- |
| [Get Film](actions/get-film.md) | read |  |
| [List Films](actions/list-films.md) | read |  |

### People

| Action | Operation | Description |
| --- | --- | --- |
| [Get Person](actions/get-person.md) | read |  |
| [List People](actions/list-people.md) | read |  |

### Planets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Planet](actions/get-planet.md) | read |  |
| [List Planets](actions/list-planets.md) | read |  |

### Species

| Action | Operation | Description |
| --- | --- | --- |
| [Get Species](actions/get-species.md) | read |  |
| [List Species](actions/list-species.md) | read |  |

### Starships

| Action | Operation | Description |
| --- | --- | --- |
| [Get Starship](actions/get-starship.md) | read |  |
| [List Starships](actions/list-starships.md) | read |  |

### Vehicles

| Action | Operation | Description |
| --- | --- | --- |
| [Get Vehicle](actions/get-vehicle.md) | read |  |
| [List Vehicles](actions/list-vehicles.md) | read |  |

