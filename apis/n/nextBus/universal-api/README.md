# <img src="https://images.mindcloud.co/apps/icons/next-bus_1777307496501.png" alt="NextBus logo" width="28" height="28"> NextBus: Universal API

Access public transit agencies, routes, stops, and predictions

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nextBus/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 14
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://webservices.nextbus.com/
- **Vendor API docs:** https://retro.umoiq.com/xmlFeedDocs/NextBusXMLFeed.pdf

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Agencies](actions/list-agencies.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nextBus/actions/list-agencies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (14)

### Agency

| Action | Operation | Description |
| --- | --- | --- |
| [List Agencies](actions/list-agencies.md) | read | Retrieves transit agencies from NextBus. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Active Messages](actions/list-active-messages.md) | read | Retrieves active messages from NextBus. |
| [List Active Messages For Route](actions/list-active-messages-for-route.md) | read | Retrieves active route messages from NextBus. |

### Prediction

| Action | Operation | Description |
| --- | --- | --- |
| [Get Predictions By Route And Stop](actions/get-predictions-by-route-and-stop.md) | read | Retrieves stop predictions from NextBus by route and stop. |
| [Get Predictions By Stop ID](actions/get-predictions-by-stop-id.md) | read | Retrieves stop predictions from NextBus by stop ID. |
| [Get Predictions By Stop ID And Route](actions/get-predictions-by-stop-id-and-route.md) | read | Retrieves stop predictions from NextBus by stop ID and route. |
| [Get Predictions For Multiple Stops](actions/get-predictions-for-multiple-stops.md) | read | Retrieves stop predictions from NextBus for multiple stops. |

### Route

| Action | Operation | Description |
| --- | --- | --- |
| [List Routes](actions/list-routes.md) | read | Retrieves routes for an agency from NextBus. |

### Route Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [Get Route Config](actions/get-route-config.md) | read | Retrieves a route configuration from NextBus. |
| [List Route Configs](actions/list-route-configs.md) | read | Retrieves route configurations from NextBus. |

### Schedule

| Action | Operation | Description |
| --- | --- | --- |
| [Get Route Schedule](actions/get-route-schedule.md) | read | Retrieves a route schedule from NextBus. |

### Vehicle Location

| Action | Operation | Description |
| --- | --- | --- |
| [Get Recent Vehicle Locations](actions/get-recent-vehicle-locations.md) | read | Retrieves recent vehicle locations from NextBus. |
| [Get Vehicle Location](actions/get-vehicle-location.md) | read | Retrieves a vehicle location from NextBus. |
| [List Vehicle Locations](actions/list-vehicle-locations.md) | read | Retrieves changed vehicle locations from NextBus. |

