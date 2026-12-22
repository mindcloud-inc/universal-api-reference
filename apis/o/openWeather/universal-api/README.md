# <img src="https://images.mindcloud.co/apps/icons/openweather-icon_1776187550129.png" alt="OpenWeather logo" width="28" height="28"> OpenWeather: Universal API

OpenWeather provides weather, forecast, air pollution, geocoding, map, and related environmental data APIs for locations worldwide.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/openWeather/latest
- **Actions:** 58
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://openweathermap.org
- **Vendor API docs:** https://openweathermap.org/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Weather](actions/get-current-weather.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openWeather/actions/get-current-weather/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lat": 1,
    "lon": 1
  }
}'
```

## Actions (58)

### Accumulated Precipitation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Accumulated Precipitation](actions/get-accumulated-precipitation.md) | read | Retrieves accumulated precipitation data from OpenWeather. |

### Accumulated Temperature

| Action | Operation | Description |
| --- | --- | --- |
| [Get Accumulated Temperature](actions/get-accumulated-temperature.md) | read | Retrieves accumulated temperature data from OpenWeather. |

### Ai Weather Session

| Action | Operation | Description |
| --- | --- | --- |
| [Resume AI Weather Session](actions/resume-ai-weather-session.md) | update | Continues an OpenWeather AI weather assistant session. |
| [Start AI Weather Session](actions/start-ai-weather-session.md) | create | Starts an OpenWeather AI weather assistant session. |

### Air Pollution

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Air Pollution](actions/get-current-air-pollution.md) | read | Retrieves current air pollution data from OpenWeather. |

### Air Pollution Forecast

| Action | Operation | Description |
| --- | --- | --- |
| [Get Air Pollution Forecast](actions/get-air-pollution-forecast.md) | read | Retrieves an air pollution forecast from OpenWeather. |

### Air Pollution History

| Action | Operation | Description |
| --- | --- | --- |
| [Get Air Pollution History](actions/get-air-pollution-history.md) | read | Retrieves air pollution history from OpenWeather. |

### Climatic Forecast

| Action | Operation | Description |
| --- | --- | --- |
| [Get Climatic Forecast](actions/get-climatic-forecast.md) | read | Retrieves a 30-day climate forecast from OpenWeather by coordinates. |
| [Get Climatic Forecast by City ID](actions/get-climatic-forecast-by-city-id.md) | read | Retrieves a 30-day climate forecast from OpenWeather by city ID. |
| [Get Climatic Forecast by City Name](actions/get-climatic-forecast-by-city-name.md) | read | Retrieves a 30-day climate forecast from OpenWeather by city name. |
| [Get Climatic Forecast by ZIP](actions/get-climatic-forecast-by-zip.md) | read | Retrieves a 30-day climate forecast from OpenWeather by ZIP code. |

### Current Weather

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Weather](actions/get-current-weather.md) | read | Retrieves current weather from OpenWeather by coordinates. |
| [Get Current Weather by City ID](actions/get-current-weather-by-city-id.md) | read | Retrieves current weather from OpenWeather by city ID. |
| [Get Current Weather by City Name](actions/get-current-weather-by-city-name.md) | read | Retrieves current weather from OpenWeather by city name. |
| [Get Current Weather by ZIP](actions/get-current-weather-by-zip.md) | read | Retrieves current weather from OpenWeather by ZIP code. |

### Daily Forecast

| Action | Operation | Description |
| --- | --- | --- |
| [Get Daily Forecast](actions/get-daily-forecast.md) | read | Retrieves a daily forecast from OpenWeather by coordinates. |
| [Get Daily Forecast by City ID](actions/get-daily-forecast-by-city-id.md) | read | Retrieves a daily forecast from OpenWeather by city ID. |
| [Get Daily Forecast by City Name](actions/get-daily-forecast-by-city-name.md) | read | Retrieves a daily forecast from OpenWeather by city name. |
| [Get Daily Forecast by ZIP](actions/get-daily-forecast-by-zip.md) | read | Retrieves a daily forecast from OpenWeather by ZIP code. |

### Daily Weather Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get One Call Daily Summary](actions/get-one-call-daily-summary.md) | read | Retrieves a One Call daily summary from OpenWeather. |

### Fire Weather Index

| Action | Operation | Description |
| --- | --- | --- |
| [Get Fire Weather Index](actions/get-fire-weather-index.md) | read | Retrieves the fire weather index from OpenWeather. |

### Fire Weather Index Forecast

| Action | Operation | Description |
| --- | --- | --- |
| [Get Fire Weather Index Forecast](actions/get-fire-weather-index-forecast.md) | read | Retrieves a fire weather index forecast from OpenWeather. |

### Fire Weather Map Tile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Fire Weather Map Tile](actions/get-fire-weather-map-tile.md) | read | Retrieves a fire weather map tile from OpenWeather. |

### Forecast

| Action | Operation | Description |
| --- | --- | --- |
| [Get 5 Day Forecast](actions/get-five-day-forecast.md) | read | Retrieves a 5-day forecast from OpenWeather by coordinates. |
| [Get 5 Day Forecast by City ID](actions/get-five-day-forecast-by-city-id.md) | read | Retrieves a 5-day forecast from OpenWeather by city ID. |
| [Get 5 Day Forecast by City Name](actions/get-five-day-forecast-by-city-name.md) | read | Retrieves a 5-day forecast from OpenWeather by city name. |
| [Get 5 Day Forecast by ZIP](actions/get-five-day-forecast-by-zip.md) | read | Retrieves a 5-day forecast from OpenWeather by ZIP code. |

### Historical Weather

| Action | Operation | Description |
| --- | --- | --- |
| [Get Historical Weather](actions/get-historical-weather.md) | read | Retrieves historical weather data from OpenWeather. |

### Hourly Forecast

| Action | Operation | Description |
| --- | --- | --- |
| [Get Hourly Forecast](actions/get-hourly-forecast.md) | read | Retrieves an hourly forecast from OpenWeather by coordinates. |
| [Get Hourly Forecast by City ID](actions/get-hourly-forecast-by-city-id.md) | read | Retrieves an hourly forecast from OpenWeather by city ID. |
| [Get Hourly Forecast by City Name](actions/get-hourly-forecast-by-city-name.md) | read | Retrieves an hourly forecast from OpenWeather by city name. |
| [Get Hourly Forecast by ZIP](actions/get-hourly-forecast-by-zip.md) | read | Retrieves an hourly forecast from OpenWeather by ZIP code. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Geocode Location by Name](actions/geocode-location-by-name.md) | read | Finds matching OpenWeather locations by name. |
| [Geocode ZIP Code](actions/geocode-zip-code.md) | read | Finds an OpenWeather location by ZIP code. |
| [Reverse Geocode Coordinates](actions/reverse-geocode-coordinates.md) | read | Finds OpenWeather locations by geographic coordinates. |

### One Call Time Machine

| Action | Operation | Description |
| --- | --- | --- |
| [Get One Call Time Machine](actions/get-one-call-time-machine.md) | read | Retrieves One Call weather from OpenWeather for a timestamp. |

### One Call Weather

| Action | Operation | Description |
| --- | --- | --- |
| [Get One Call Weather](actions/get-one-call-weather.md) | read | Retrieves One Call weather data from OpenWeather. |

### Solar Interval Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Solar Interval Data](actions/get-solar-interval-data.md) | read | Retrieves solar interval data from OpenWeather. |

### Solar Location

| Action | Operation | Description |
| --- | --- | --- |
| [Create Solar Location](actions/create-solar-location.md) | create | Creates a solar location in OpenWeather. |
| [Delete Solar Location](actions/delete-solar-location.md) | delete | Deletes a solar location from OpenWeather. |
| [Get Solar Location](actions/get-solar-location.md) | read | Retrieves a solar location from OpenWeather. |
| [List Solar Locations](actions/list-solar-locations.md) | read | Lists solar locations in OpenWeather. |

### Solar Panel

| Action | Operation | Description |
| --- | --- | --- |
| [Create Solar Panel](actions/create-solar-panel.md) | create | Creates a solar panel in OpenWeather. |
| [Delete Solar Panel](actions/delete-solar-panel.md) | delete | Deletes a solar panel from OpenWeather. |
| [Get Solar Panel](actions/get-solar-panel.md) | read | Retrieves a solar panel from OpenWeather. |
| [List Solar Panels](actions/list-solar-panels.md) | read | Lists solar panels in OpenWeather. |

### Statistical Weather

| Action | Operation | Description |
| --- | --- | --- |
| [Get Statistical Weather by Day](actions/get-statistical-weather-by-day.md) | read | Retrieves daily weather statistics from OpenWeather. |
| [Get Statistical Weather by Month](actions/get-statistical-weather-by-month.md) | read | Retrieves monthly weather statistics from OpenWeather. |
| [Get Statistical Weather by Year](actions/get-statistical-weather-by-year.md) | read | Retrieves yearly weather statistics from OpenWeather. |

### Weather Map Tile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Weather Map Tile](actions/get-weather-map-tile.md) | read | Retrieves a weather map tile from OpenWeather. |

### Weather Overview

| Action | Operation | Description |
| --- | --- | --- |
| [Get Weather Overview](actions/get-weather-overview.md) | read | Retrieves an OpenWeather AI weather overview by date. |

### Weather Station

| Action | Operation | Description |
| --- | --- | --- |
| [Create Weather Station](actions/create-weather-station.md) | create | Creates a weather station in your OpenWeather account. |
| [Delete Weather Station](actions/delete-weather-station.md) | delete | Deletes a weather station from your OpenWeather account. |
| [Get Weather Station](actions/get-weather-station.md) | read | Retrieves a weather station from your OpenWeather account. |
| [List Weather Stations](actions/list-weather-stations.md) | read | Lists weather stations in your OpenWeather account. |
| [Update Weather Station](actions/update-weather-station.md) | update | Updates a weather station in your OpenWeather account. |

### Weather Station Measurements

| Action | Operation | Description |
| --- | --- | --- |
| [Get Aggregated Weather Station Measurements](actions/get-aggregated-weather-station-measurements.md) | read | Retrieves aggregated weather station measurements from OpenWeather. |
| [Upload Weather Station Measurements](actions/upload-weather-station-measurements.md) | create | Uploads weather station measurements to OpenWeather. |

