# <img src="https://images.mindcloud.co/apps/icons/cropped-logo192-192x192_1774460696165.png" alt="Zeo Route Planner logo" width="28" height="28"> Zeo Route Planner: Universal API

Route planning and fleet operations platform for managing drivers, stops, routes, pickup and delivery routes, and real-time webhook events.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zeoRoutePlanner/latest
- **Category:** Support / Field Service
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://zeorouteplanner.com
- **Vendor API docs:** https://api.zeorouteplanner.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Drivers](actions/list-drivers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zeoRoutePlanner/actions/list-drivers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (13)

### Driver

| Action | Operation | Description |
| --- | --- | --- |
| [Create Driver](actions/create-driver.md) | create | Creates a new driver in Zeo Route Planner. |
| [Delete Driver](actions/delete-driver.md) | delete | Deletes an existing driver from Zeo Route Planner. |
| [List Drivers](actions/list-drivers.md) | read | Retrieves drivers from Zeo Route Planner. |

### Route

| Action | Operation | Description |
| --- | --- | --- |
| [Create Pickup Delivery Route](actions/create-pickup-delivery-route.md) | create | Creates a pickup delivery route in Zeo Route Planner. |
| [Create Route](actions/create-route.md) | create | Creates a new route in Zeo Route Planner. |
| [Delete Pickup Delivery Route](actions/delete-pickup-delivery-route.md) | delete | Deletes a pickup delivery route from Zeo Route Planner. |
| [Delete Route](actions/delete-route.md) | delete | Deletes an existing route from Zeo Route Planner. |
| [Get Pickup Delivery Route Info](actions/get-pickup-delivery-route-info.md) | read | Retrieves pickup delivery route details from Zeo Route Planner. |
| [Get Pickup Delivery Route Optimized Info](actions/get-pickup-delivery-route-optimized-info.md) | read | Retrieves optimized pickup delivery route details from Zeo Route Planner. |
| [Get Route Info](actions/get-route-info.md) | read | Retrieves route details from Zeo Route Planner. |
| [Get Route Optimized Info](actions/get-route-optimized-info.md) | read | Retrieves optimized route details from Zeo Route Planner. |
| [List Driver Routes](actions/list-driver-routes.md) | read | Retrieves routes for a driver in Zeo Route Planner. |

### Stop

| Action | Operation | Description |
| --- | --- | --- |
| [Create Stops](actions/create-stops.md) | create | Creates stops in Zeo Route Planner. |

