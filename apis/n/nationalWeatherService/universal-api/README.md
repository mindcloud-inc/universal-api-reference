# <img src="https://images.mindcloud.co/apps/icons/us-national-weather-service-logo_1777501848143.png" alt="National Weather Service logo" width="28" height="28"> National Weather Service: Universal API

Access forecasts, alerts, observations, and weather data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nationalWeatherService/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.weather.gov
- **Vendor API docs:** https://www.weather.gov/documentation/services-web-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Alert Types](actions/list-alert-types.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nationalWeatherService/actions/list-alert-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Active Alert Count

| Action | Operation | Description |
| --- | --- | --- |
| [Count Active Alerts](actions/count-active-alerts.md) | read | Retrieves active alert counts from National Weather Service. |

### Alert

| Action | Operation | Description |
| --- | --- | --- |
| [Get Alert](actions/get-alert.md) | read | Retrieves an alert from National Weather Service. |
| [List Active Alerts](actions/list-active-alerts.md) | read | Retrieves active alerts from National Weather Service. |
| [List Active Alerts By Area](actions/list-active-alerts-by-area.md) | read | Retrieves active alerts from National Weather Service by area. |
| [List Active Alerts By Marine Region](actions/list-active-alerts-by-marine-region.md) | read | Retrieves active alerts from National Weather Service by marine region. |
| [List Active Alerts By Zone](actions/list-active-alerts-by-zone.md) | read | Retrieves active alerts from National Weather Service by zone. |
| [Query Alerts](actions/query-alerts.md) | read | Retrieves alerts from National Weather Service. |

### Alert Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Alert Types](actions/list-alert-types.md) | read | Retrieves alert types from National Weather Service. |

### Center Weather Advisory

| Action | Operation | Description |
| --- | --- | --- |
| [List Center Weather Advisories](actions/list-center-weather-advisories.md) | read | Retrieves center weather advisories from National Weather Service. |

### Forecast Office

| Action | Operation | Description |
| --- | --- | --- |
| [Get Forecast Office](actions/get-forecast-office.md) | read | Retrieves a forecast office from National Weather Service. |

### Gridpoint Forecast

| Action | Operation | Description |
| --- | --- | --- |
| [Get Gridpoint Forecast](actions/get-gridpoint-forecast.md) | read | Retrieves the forecast for a National Weather Service gridpoint. |

### Gridpoint Hourly Forecast

| Action | Operation | Description |
| --- | --- | --- |
| [Get Gridpoint Hourly Forecast](actions/get-gridpoint-hourly-forecast.md) | read | Retrieves the hourly forecast for a National Weather Service gridpoint. |

### Gridpoint Raw Forecast Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Gridpoint Raw Forecast Data](actions/get-gridpoint-raw-forecast-data.md) | read | Retrieves raw forecast data for a National Weather Service gridpoint. |

### Observation Station

| Action | Operation | Description |
| --- | --- | --- |
| [Get Observation Station](actions/get-observation-station.md) | read | Retrieves an observation station from National Weather Service. |
| [List Gridpoint Observation Stations](actions/list-gridpoint-observation-stations.md) | read | Retrieves observation stations for a National Weather Service gridpoint. |
| [List Observation Stations](actions/list-observation-stations.md) | read | Retrieves observation stations from National Weather Service. |
| [List Point Observation Stations](actions/list-point-observation-stations.md) | read | Retrieves observation stations for a National Weather Service point. |
| [List Zone Observation Stations](actions/list-zone-observation-stations.md) | read | Retrieves observation stations for a National Weather Service zone. |

### Office Briefing

| Action | Operation | Description |
| --- | --- | --- |
| [Get Office Briefing](actions/get-office-briefing.md) | read | Retrieves an office briefing from National Weather Service. |

### Office Headline

| Action | Operation | Description |
| --- | --- | --- |
| [Get Office Headline](actions/get-office-headline.md) | read | Retrieves an office headline from National Weather Service. |
| [List Office Headlines](actions/list-office-headlines.md) | read | Retrieves office headlines from National Weather Service. |

### Office Weather Story

| Action | Operation | Description |
| --- | --- | --- |
| [Get Office Weather Stories](actions/get-office-weather-stories.md) | read | Retrieves office weather stories from National Weather Service. |

### Point Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Resolve Point Metadata](actions/resolve-point-metadata.md) | read | Retrieves point metadata from National Weather Service by coordinates. |

### Point Weather Radio Script

| Action | Operation | Description |
| --- | --- | --- |
| [Get Point Weather Radio Script](actions/get-point-weather-radio-script.md) | read | Retrieves the weather radio script for a National Weather Service point. |

### Sigmet Or Airmet

| Action | Operation | Description |
| --- | --- | --- |
| [List SIGMETs And AIRMETs](actions/list-sigmets-and-airmets.md) | read | Retrieves SIGMETs and AIRMETs from National Weather Service. |

### Station Observation

| Action | Operation | Description |
| --- | --- | --- |
| [Get Latest Station Observation](actions/get-latest-station-observation.md) | read | Retrieves the latest observation for a National Weather Service station. |
| [Get Station Observation By Time](actions/get-station-observation-by-time.md) | read | Retrieves a station observation from National Weather Service by time. |
| [List Station Observations](actions/list-station-observations.md) | read | Retrieves observations for a National Weather Service station. |

### Terminal Aerodrome Forecast

| Action | Operation | Description |
| --- | --- | --- |
| [List Station TAFs](actions/list-station-tafs.md) | read | Retrieves station TAFs from National Weather Service. |

### Text Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Latest Product By Type And Location](actions/get-latest-product-by-type-and-location.md) | read | Retrieves the latest text product from National Weather Service by type and location. |
| [Get Text Product](actions/get-text-product.md) | read | Retrieves a text product from National Weather Service. |
| [List Products By Type](actions/list-products-by-type.md) | read | Retrieves text products from National Weather Service by type. |
| [Search Text Products](actions/search-text-products.md) | read | Retrieves text products from National Weather Service. |

### Text Product Location

| Action | Operation | Description |
| --- | --- | --- |
| [List Text Product Locations](actions/list-text-product-locations.md) | read | Retrieves text product locations from National Weather Service. |

### Text Product Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Text Product Types](actions/list-text-product-types.md) | read | Retrieves text product types from National Weather Service. |

### Zone

| Action | Operation | Description |
| --- | --- | --- |
| [Get Zone](actions/get-zone.md) | read | Retrieves a zone from National Weather Service. |
| [List Zones](actions/list-zones.md) | read | Retrieves zones from National Weather Service. |
| [List Zones By Type](actions/list-zones-by-type.md) | read | Retrieves zones from National Weather Service by type. |

### Zone Forecast

| Action | Operation | Description |
| --- | --- | --- |
| [Get Zone Forecast](actions/get-zone-forecast.md) | read | Retrieves a zone forecast from National Weather Service. |

### Zone Forecast Observation

| Action | Operation | Description |
| --- | --- | --- |
| [List Zone Forecast Observations](actions/list-zone-forecast-observations.md) | read | Retrieves observations for a National Weather Service forecast zone. |

