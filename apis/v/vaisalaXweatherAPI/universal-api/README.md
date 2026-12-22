# <img src="https://images.mindcloud.co/apps/icons/vaisala-xweather-api_1774900768765.png" alt="Vaisala Xweather logo" width="28" height="28"> Vaisala Xweather: Universal API

Get weather, forecast, alert, air quality, lightning, maritime, road weather, and environmental data from the Vaisala Xweather Weather API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/vaisalaXweatherAPI/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.xweather.com/
- **Vendor API docs:** https://www.xweather.com/docs/weather-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Place](actions/get-place.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vaisalaXweatherAPI/actions/get-place/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "seattle,wa"
  }
}'
```

## Actions (24)

### Alerts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Alert Summaries Within Area](actions/get-alert-summaries-within-area.md) | read | Retrieves alert summaries within an area from Vaisala Xweather API. |
| [Get Alert Summary](actions/get-alert-summary.md) | read | Retrieves alert summary data from Vaisala Xweather API. |
| [List Alerts](actions/list-alerts.md) | read | Retrieves alerts from Vaisala Xweather API. |
| [Search Alert Summaries](actions/search-alert-summaries.md) | read | Finds alert summaries in Vaisala Xweather API. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Air Quality Index](actions/get-air-quality-index.md) | read | Retrieves air quality index data from Vaisala Xweather API. |
| [Get Air Quality Index Along Route](actions/get-air-quality-index-along-route.md) | read | Retrieves air quality index data along a route from Vaisala Xweather API. |
| [Get Conditions Along Route](actions/get-conditions-along-route.md) | read | Retrieves conditions along a route from Vaisala Xweather API. |
| [Get Conditions Summary](actions/get-conditions-summary.md) | read | Retrieves conditions summary data from Vaisala Xweather API. |
| [Get Current Conditions](actions/get-current-conditions.md) | read | Retrieves current conditions from Vaisala Xweather API. |
| [Get Current Observations](actions/get-current-observations.md) | read | Retrieves current observations from Vaisala Xweather API. |
| [Get Forecast](actions/get-forecast.md) | read | Retrieves forecast data from Vaisala Xweather API. |
| [Get Forecast Along Route](actions/get-forecast-along-route.md) | read | Retrieves forecast data along a route from Vaisala Xweather API. |
| [Get Observation Summary](actions/get-observation-summary.md) | read | Retrieves observation summary data from Vaisala Xweather API. |
| [Get Observations Along Route](actions/get-observations-along-route.md) | read | Retrieves observations along a route from Vaisala Xweather API. |
| [Get Place](actions/get-place.md) | read | Retrieves place details from Vaisala Xweather API. |
| [List Archived Observations](actions/list-archived-observations.md) | read | Retrieves archived observations from Vaisala Xweather API. |
| [List Archived Observations Within Area](actions/list-archived-observations-within-area.md) | read | Retrieves archived observations within an area from Vaisala Xweather API. |
| [List Closest Archived Observations](actions/list-closest-archived-observations.md) | read | Retrieves closest archived observations from Vaisala Xweather API. |
| [List Closest Observations](actions/list-closest-observations.md) | read | Retrieves closest observations from Vaisala Xweather API. |
| [List Closest Places](actions/list-closest-places.md) | read | Retrieves closest places from Vaisala Xweather API. |
| [List Observations Within Area](actions/list-observations-within-area.md) | read | Retrieves observations within an area from Vaisala Xweather API. |
| [List Places Within Area](actions/list-places-within-area.md) | read | Retrieves places within an area from Vaisala Xweather API. |
| [Search Observations](actions/search-observations.md) | read | Finds observations in Vaisala Xweather API. |
| [Search Places](actions/search-places.md) | read | Finds places in Vaisala Xweather API. |

