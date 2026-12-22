# <img src="https://images.mindcloud.co/apps/icons/caltrain_1776356785432.png" alt="Caltrain logo" width="28" height="28"> Caltrain: Universal API

Track Caltrain routes, stops, service alerts, and live train data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/caltrain/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.caltrain.com
- **Vendor API docs:** https://www.caltrain.com/developer-resources

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Stop Alerts](actions/get-stop-alerts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/caltrain/actions/get-stop-alerts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "stopId": "22nd_street"
  }
}'
```

## Actions (12)

### Alerts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stop Alerts](actions/get-stop-alerts.md) | read | Retrieves alerts for a Caltrain stop. |
| [List Node Service Alerts](actions/list-node-service-alerts.md) | read | Retrieves service alerts for a Caltrain node. |
| [List Service Alerts](actions/list-service-alerts.md) | read | Retrieves Caltrain service alerts. |

### Amenity

| Action | Operation | Description |
| --- | --- | --- |
| [List Stop Amenities](actions/list-stop-amenities.md) | read | Retrieves amenities for a Caltrain stop. |
| [Search Amenities](actions/search-amenities.md) | read | Finds Caltrain amenities within map bounds. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Search Locations](actions/search-locations.md) | read | Finds Caltrain locations by search query. |

### Route

| Action | Operation | Description |
| --- | --- | --- |
| [List Routes](actions/list-routes.md) | read | Retrieves Caltrain routes. |

### Schedules

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stop Predictions](actions/get-stop-predictions.md) | read | Retrieves arrival predictions for a Caltrain stop. |
| [Get Trip Updates Feed](actions/list-trip-updates.md) | read | Retrieves the Caltrain trip updates feed. |

### Stop

| Action | Operation | Description |
| --- | --- | --- |
| [List Nearby Stops](actions/list-nearby-stops.md) | read | Finds Caltrain stops near a location. |
| [List Route Stops](actions/list-route-stops.md) | read | Retrieves stops for a Caltrain route. |

### Vehicle Position

| Action | Operation | Description |
| --- | --- | --- |
| [Get Vehicle Positions Feed](actions/list-vehicle-positions.md) | read | Retrieves the Caltrain vehicle positions feed. |

