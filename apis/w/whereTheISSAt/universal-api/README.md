# <img src="https://images.mindcloud.co/apps/icons/where-the-issat_1785420726068.png" alt="Where the ISS at logo" width="28" height="28"> Where the ISS at: Universal API

Track the International Space Station, retrieve historical orbital positions and TLE data, and look up timezone information for coordinates.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/whereTheISSAt/latest
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://wheretheiss.at/
- **Vendor API docs:** https://wheretheiss.at/w/developer

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Coordinate Timezone](actions/get-coordinate-timezone.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whereTheISSAt/actions/get-coordinate-timezone/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "latitude": 1,
    "longitude": 1
  }
}'
```

## Actions (5)

### Coordinate Timezone

| Action | Operation | Description |
| --- | --- | --- |
| [Get Coordinate Timezone](actions/get-coordinate-timezone.md) | read |  |

### Satellite

| Action | Operation | Description |
| --- | --- | --- |
| [List Satellites](actions/list-satellites.md) | read |  |

### Satellite Position

| Action | Operation | Description |
| --- | --- | --- |
| [Get Satellite Position](actions/get-satellite-position.md) | read |  |
| [Get Satellite Positions](actions/get-satellite-positions.md) | read |  |

### Satellite Tle

| Action | Operation | Description |
| --- | --- | --- |
| [Get Satellite TLE](actions/get-satellite-tle.md) | read |  |

