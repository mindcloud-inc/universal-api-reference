# <img src="https://images.mindcloud.co/apps/icons/favicon-14_1775483013436.png" alt="Ambee logo" width="28" height="28"> Ambee: Universal API

Access climate, air quality, pollen, weather, wildfire, disaster, geocoding, and elevation data from Ambee.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ambee/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.getambee.com/
- **Vendor API docs:** https://docs.ambeedata.com/apis/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Geocode By Place](actions/geocode-by-place.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ambee/actions/geocode-by-place/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "place": "new york"
  }
}'
```

## Actions (19)

### Air Quality

| Action | Operation | Description |
| --- | --- | --- |
| [Get Air Quality Forecast By Coordinates](actions/get-air-quality-forecast-by-coordinates.md) | read | Retrieves air quality forecasts in Ambee by coordinates. |
| [Get Latest Air Quality By City](actions/get-latest-air-quality-by-city.md) | read | Retrieves latest air quality data in Ambee by city. |
| [Get Latest Air Quality By Coordinates](actions/get-latest-air-quality-by-coordinates.md) | read | Retrieves latest air quality data in Ambee by coordinates. |
| [Get Latest Air Quality By Country Code](actions/get-latest-air-quality-by-country-code.md) | read | Retrieves latest air quality data in Ambee by country code. |
| [Get Latest Air Quality By Postal Code](actions/get-latest-air-quality-by-postal-code.md) | read | Retrieves latest air quality data in Ambee by postal code. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Geocode By Place](actions/geocode-by-place.md) | read | Retrieves location coordinates in Ambee by place name. |
| [Reverse Geocode By Coordinates](actions/reverse-geocode-by-coordinates.md) | read | Retrieves nearby location details in Ambee by coordinates. |

### Pollen

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Latest Pollen By Coordinates](actions/retrieve-latest-pollen-by-coordinates.md) | read | Retrieves latest pollen data in Ambee by coordinates. |
| [Retrieve Latest Pollen By Place](actions/retrieve-latest-pollen-by-place.md) | read | Retrieves latest pollen data in Ambee by place name. |
| [Retrieve Pollen Forecast By Coordinates](actions/retrieve-pollen-forecast-by-coordinates.md) | read | Retrieves pollen forecasts in Ambee by coordinates. |
| [Retrieve Pollen Forecast By Place](actions/retrieve-pollen-forecast-by-place.md) | read | Retrieves pollen forecasts in Ambee by place name. |
| [Retrieve Pollen 120hr Forecast By Coordinates](actions/retrieve-pollen120hr-forecast-by-coordinates.md) | read | Retrieves 120-hour pollen forecasts in Ambee by coordinates. |
| [Retrieve Pollen 120hr Forecast By Place](actions/retrieve-pollen120hr-forecast-by-place.md) | read | Retrieves 120-hour pollen forecasts in Ambee by place name. |

### Weather

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve Latest Weather By Coordinates](actions/retrieve-latest-weather-by-coordinates.md) | read | Retrieves latest weather data in Ambee by coordinates. |
| [Retrieve Weather Forecast By Coordinates](actions/retrieve-weather-forecast-by-coordinates.md) | read | Retrieves weather forecasts in Ambee by coordinates. |

### Wildfire

| Action | Operation | Description |
| --- | --- | --- |
| [Get Latest Wildfire By Coordinates](actions/get-latest-wildfire-by-coordinates.md) | read | Retrieves latest wildfire data in Ambee by coordinates. |
| [Get Wildfire Forecast By Coordinates](actions/get-wildfire-forecast-by-coordinates.md) | read | Retrieves wildfire risk forecasts in Ambee by coordinates. |
| [Retrieve Latest Wildfire By Place](actions/retrieve-latest-wildfire-by-place.md) | read | Retrieves latest wildfire data in Ambee by place name. |
| [Retrieve Wildfire Forecast By Place](actions/retrieve-wildfire-forecast-by-place.md) | read | Retrieves wildfire risk forecasts in Ambee by place name. |

