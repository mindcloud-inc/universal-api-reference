# <img src="https://images.mindcloud.co/apps/icons/electricity-maps_1776093362179.png" alt="Electricity Maps logo" width="28" height="28"> Electricity Maps: Universal API

Electricity Maps provides real-time, historical, and forecasted electricity and carbon data by zone, geolocation, and data center region.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/electricityMaps/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.electricitymaps.com
- **Vendor API docs:** https://app.electricitymaps.com/developer-hub/api/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Latest Carbon Intensity](actions/get-latest-carbon-intensity.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/electricityMaps/actions/get-latest-carbon-intensity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "zone": "string"
  }
}'
```

## Actions (30)

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Zone](actions/get-zone.md) | read |  |
| [List Data Centers](actions/list-data-centers.md) | read |  |
| [List Zones](actions/list-zones.md) | read |  |

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Carbon Free Energy Forecast](actions/get-carbon-free-energy-forecast.md) | read |  |
| [Get Carbon Free Energy History](actions/get-carbon-free-energy-history.md) | read |  |
| [Get Carbon Intensity Forecast](actions/get-carbon-intensity-forecast.md) | read |  |
| [Get Carbon Intensity History](actions/get-carbon-intensity-history.md) | read |  |
| [Get Electricity Mix Forecast](actions/get-electricity-mix-forecast.md) | read |  |
| [Get Electricity Mix History](actions/get-electricity-mix-history.md) | read |  |
| [Get Fossil Carbon Intensity Forecast](actions/get-fossil-carbon-intensity-forecast.md) | read |  |
| [Get Fossil Carbon Intensity History](actions/get-fossil-carbon-intensity-history.md) | read |  |
| [Get Latest Carbon Free Energy](actions/get-latest-carbon-free-energy.md) | read |  |
| [Get Latest Carbon Intensity](actions/get-latest-carbon-intensity.md) | read |  |
| [Get Latest Electricity Flows](actions/get-latest-electricity-flows.md) | read |  |
| [Get Latest Electricity Mix](actions/get-latest-electricity-mix.md) | read |  |
| [Get Latest Fossil Carbon Intensity](actions/get-latest-fossil-carbon-intensity.md) | read |  |
| [Get Latest Renewable Energy](actions/get-latest-renewable-energy.md) | read |  |
| [Get Past Carbon Free Energy](actions/get-past-carbon-free-energy.md) | read |  |
| [Get Past Carbon Intensity](actions/get-past-carbon-intensity.md) | read |  |
| [Get Past Electricity Mix](actions/get-past-electricity-mix.md) | read |  |
| [Get Past Fossil Carbon Intensity](actions/get-past-fossil-carbon-intensity.md) | read |  |
| [Get Past Range Carbon Free Energy](actions/get-past-range-carbon-free-energy.md) | read |  |
| [Get Past Range Carbon Intensity](actions/get-past-range-carbon-intensity.md) | read |  |
| [Get Past Range Electricity Mix](actions/get-past-range-electricity-mix.md) | read |  |
| [Get Past Range Fossil Carbon Intensity](actions/get-past-range-fossil-carbon-intensity.md) | read |  |
| [Get Past Range Renewable Energy](actions/get-past-range-renewable-energy.md) | read |  |
| [Get Past Renewable Energy](actions/get-past-renewable-energy.md) | read |  |
| [Get Renewable Energy Forecast](actions/get-renewable-energy-forecast.md) | read |  |
| [Get Renewable Energy History](actions/get-renewable-energy-history.md) | read |  |

### Queries

| Action | Operation | Description |
| --- | --- | --- |
| [Get Updated Since](actions/get-updated-since.md) | read |  |

