# <img src="https://images.mindcloud.co/apps/icons/forecast_1774383074062.png" alt="Forecast logo" width="28" height="28"> Forecast: Universal API

Generate demand and time-series forecasts with ForecastAPI

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/forecast/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://forecastapi.com
- **Vendor API docs:** https://forecastapi.com/docs/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Generate Forecast](actions/generate-forecast.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/forecast/actions/generate-forecast/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "identifier": "SKU-12345",
    "data": {},
    "periods": "6",
    "frequency": "M",
    "data[].date": "2024-01-01",
    "data[].value": "120"
  }
}'
```

## Actions (2)

### Dataset

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Forecast](actions/generate-forecast.md) | read | Generates forecasts in Forecast. |
| [Generate Traffic Forecast](actions/generate-traffic-forecast.md) | read | Generates traffic forecasts in Forecast. |

