# <img src="https://images.mindcloud.co/apps/icons/iqair-airvisual-icon_1776185541017.png" alt="IQAir AirVisual logo" width="28" height="28"> IQAir AirVisual: Universal API

Access IQAir AirVisual v2 air-quality and weather data, including supported countries, states, cities, city observations, nearest-city observations, station lookup, station observations, nearest-station observations, and global city ranking where available for the connected API plan.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/iQAirAirVisual/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 11
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.iqair.com/
- **Vendor API docs:** https://api-docs.iqair.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Countries](actions/list-countries.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iQAirAirVisual/actions/list-countries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (11)

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Get City Air Quality](actions/get-city-air-quality.md) | read |  |
| [Get City Ranking](actions/get-city-ranking.md) | read |  |
| [Get Nearest City Air Quality](actions/get-nearest-city-air-quality.md) | read |  |
| [Get Nearest City Air Quality By IP](actions/get-nearest-city-air-quality-by-ip.md) | read |  |
| [Get Nearest Station Air Quality](actions/get-nearest-station-air-quality.md) | read |  |
| [Get Nearest Station Air Quality By IP](actions/get-nearest-station-air-quality-by-ip.md) | read |  |
| [Get Station Air Quality](actions/get-station-air-quality.md) | read |  |
| [List Cities](actions/list-cities.md) | read |  |
| [List Countries](actions/list-countries.md) | read |  |
| [List States](actions/list-states.md) | read |  |
| [List Stations](actions/list-stations.md) | read |  |

