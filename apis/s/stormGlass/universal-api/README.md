# <img src="https://images.mindcloud.co/apps/icons/favicon-docs-stormglass-io-48x48_1777646899369.png" alt="Storm Glass logo" width="28" height="28"> Storm Glass: Universal API

Storm Glass provides global weather, marine, tide, astronomy, solar, bio, historical weather, and elevation data by coordinate through a REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/stormGlass/latest
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://stormglass.io/
- **Vendor API docs:** https://docs.stormglass.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Astronomy](actions/get-astronomy.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stormGlass/actions/get-astronomy/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lat": "37.7749",
    "lng": "-122.4194"
  }
}'
```

## Actions (9)

### Astronomy

| Action | Operation | Description |
| --- | --- | --- |
| [Get Astronomy](actions/get-astronomy.md) | read | Retrieves astronomy data from Storm Glass. |

### Biodata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bio Data](actions/get-bio-data.md) | read | Retrieves bio data from Storm Glass. |

### Elevation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Elevation](actions/get-elevation.md) | read | Retrieves elevation data from Storm Glass. |

### Historicalweather

| Action | Operation | Description |
| --- | --- | --- |
| [Get Historical Weather](actions/get-historical-weather.md) | read | Retrieves historical weather data from Storm Glass. |

### Marineforecast

| Action | Operation | Description |
| --- | --- | --- |
| [Get Marine Forecast](actions/get-marine-forecast.md) | read | Retrieves marine weather forecasts from Storm Glass. |

### Solardata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Solar Data](actions/get-solar-data.md) | read | Retrieves solar data from Storm Glass. |

### Tideextreme

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tide Extremes](actions/get-tide-extremes.md) | read | Retrieves tide extremes from Storm Glass. |

### Tidesealevel

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tide Sea Level](actions/get-tide-sea-level.md) | read | Retrieves tide sea-level data from Storm Glass. |

### Weatherforecast

| Action | Operation | Description |
| --- | --- | --- |
| [Get Weather Forecast](actions/get-weather-forecast.md) | read | Retrieves weather forecasts from Storm Glass. |

