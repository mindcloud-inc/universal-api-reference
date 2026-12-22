# <img src="https://images.mindcloud.co/apps/icons/airnow-icon_1775761501688.png" alt="AirNow logo" width="28" height="28"> AirNow: Universal API

Access AirNow air quality forecasts, current observations, historical observations, and monitoring-site data for reporting areas across the United States.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/airNow/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://docs.airnowapi.org/
- **Vendor API docs:** https://docs.airnowapi.org/webservices

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Current Observations by Zip Code](actions/list-current-observations-by-zip-code.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/airNow/actions/list-current-observations-by-zip-code/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "zipCode": "string"
  }
}'
```

## Actions (7)

### Monitors

| Action | Operation | Description |
| --- | --- | --- |
| [List Monitoring Site Observations](actions/list-monitoring-site-observations.md) | read | Retrieves monitoring site observations from AirNow within a geographic area. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [List Current Observations by Latitude Longitude](actions/list-current-observations-by-latitude-longitude.md) | read | Retrieves current air quality observations from AirNow by latitude and longitude. |
| [List Current Observations by Zip Code](actions/list-current-observations-by-zip-code.md) | read | Retrieves current air quality observations from AirNow by zip code. |
| [List Forecasts by Latitude Longitude](actions/list-forecasts-by-latitude-longitude.md) | read | Retrieves air quality forecasts from AirNow by latitude and longitude. |
| [List Forecasts by Zip Code](actions/list-forecasts-by-zip-code.md) | read | Retrieves air quality forecasts from AirNow by zip code. |
| [List Historical Observations by Latitude Longitude](actions/list-historical-observations-by-latitude-longitude.md) | read | Retrieves historical air quality observations from AirNow by latitude and longitude. |
| [List Historical Observations by Zip Code](actions/list-historical-observations-by-zip-code.md) | read | Retrieves historical air quality observations from AirNow by zip code. |

