# <img src="https://images.mindcloud.co/apps/icons/pirate-weather_1775769177095.png" alt="Pirate Weather logo" width="28" height="28"> Pirate Weather: Universal API

Get weather forecasts and current conditions with Pirate Weather

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pirateWeather/latest
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://docs.pirateweather.net/en/latest/
- **Vendor API docs:** https://docs.pirateweather.net/en/latest/API/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Forecast](actions/get-forecast.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pirateWeather/actions/get-forecast/run" \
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

## Actions (13)

### Currentconditions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Conditions](actions/get-current-conditions.md) | read | Retrieves current conditions from Pirate Weather. |

### Dailyforecast

| Action | Operation | Description |
| --- | --- | --- |
| [Get Daily Forecast](actions/get-daily-forecast.md) | read | Retrieves a daily forecast from Pirate Weather. |

### Daynightforecast

| Action | Operation | Description |
| --- | --- | --- |
| [Get Day/Night Forecast](actions/get-day-night-forecast.md) | read | Retrieves a day and night forecast from Pirate Weather. |

### Extendedhourlyforecast

| Action | Operation | Description |
| --- | --- | --- |
| [Get Extended Hourly Forecast](actions/get-extended-hourly-forecast.md) | read | Retrieves an extended hourly forecast from Pirate Weather. |

### Forecast

| Action | Operation | Description |
| --- | --- | --- |
| [Get Forecast](actions/get-forecast.md) | read | Retrieves a weather forecast from Pirate Weather. |
| [Get Forecast With Extra Fields](actions/get-forecast-with-extra-fields.md) | read | Retrieves a forecast with extra fields from Pirate Weather. |

### Historicalcurrentconditions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Historical Current Conditions](actions/get-historical-current-conditions.md) | read | Retrieves historical current conditions from Pirate Weather. |

### Historicaldailyweather

| Action | Operation | Description |
| --- | --- | --- |
| [Get Historical Daily Weather](actions/get-historical-daily-weather.md) | read | Retrieves historical daily weather from Pirate Weather. |

### Historicalhourlyweather

| Action | Operation | Description |
| --- | --- | --- |
| [Get Historical Hourly Weather](actions/get-historical-hourly-weather.md) | read | Retrieves historical hourly weather from Pirate Weather. |

### Historicalweather

| Action | Operation | Description |
| --- | --- | --- |
| [Get Historical Detailed Weather](actions/get-historical-detailed-weather.md) | read | Retrieves detailed historical weather from Pirate Weather. |
| [Get Historical Weather](actions/get-historical-weather.md) | read | Retrieves historical weather from Pirate Weather. |

### Hourlyforecast

| Action | Operation | Description |
| --- | --- | --- |
| [Get Hourly Forecast](actions/get-hourly-forecast.md) | read | Retrieves an hourly forecast from Pirate Weather. |

### Weatheralerts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Weather Alerts](actions/get-weather-alerts.md) | read | Retrieves weather alerts from Pirate Weather. |

