# <img src="https://images.mindcloud.co/apps/icons/unnamed_1774299699382.png" alt="Track-POD logo" width="28" height="28"> Track-POD: Universal API

Last-mile delivery and electronic proof-of-delivery platform for managing orders, routes, drivers, vehicles, and delivery tracking.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/trackPOD/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.track-pod.com/
- **Vendor API docs:** https://api.track-pod.com/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Test Authorization](actions/test-authorization.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trackPOD/actions/test-authorization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Authorization Check

| Action | Operation | Description |
| --- | --- | --- |
| [Test Authorization](actions/test-authorization.md) | read | Retrieves authorization and rate limit status from Track-POD. |

### Driver

| Action | Operation | Description |
| --- | --- | --- |
| [Add Driver](actions/add-driver.md) | create | Creates a new driver in Track-POD. |
| [Delete Driver By Id](actions/delete-driver-by-id.md) | delete | Deletes an existing driver from Track-POD by ID. |
| [Get Driver By Id](actions/get-driver-by-id.md) | read | Retrieves a driver from Track-POD by ID. |
| [List Drivers](actions/list-drivers.md) | read | Retrieves drivers from Track-POD. |
| [Update Driver](actions/update-driver.md) | update | Updates an existing driver in Track-POD. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Add Existing Order To Route](actions/add-existing-order-to-route.md) | update | Updates a Track-POD route by adding an existing order. |
| [Add Existing Order To Route By Code](actions/add-existing-order-to-route-by-code.md) | update | Updates a Track-POD route by adding an existing order by number. |
| [Add Unscheduled Order](actions/add-unscheduled-order.md) | create | Creates a new unscheduled order in Track-POD. |
| [Add Unscheduled Orders Bulk](actions/add-unscheduled-orders-bulk.md) | create | Creates new unscheduled orders in bulk in Track-POD. |
| [Delete Order By Id](actions/delete-order-by-id.md) | delete | Deletes an existing order from Track-POD by ID. |
| [Delete Order By Number](actions/delete-order-by-number.md) | delete | Deletes an existing order from Track-POD by number. |
| [Get Order By Id](actions/get-order-by-id.md) | read | Retrieves an order from Track-POD by ID. |
| [Get Order By Number](actions/get-order-by-number.md) | read | Retrieves an order from Track-POD by number. |
| [List Orders By Date](actions/list-orders-by-date.md) | read | Retrieves orders from Track-POD by date. |
| [List Orders By Status Date](actions/list-orders-by-status-date.md) | read | Retrieves orders from Track-POD by status date using UTC time. |
| [Update Order](actions/update-order.md) | update | Updates an existing order in Track-POD. |

### Reject Reason

| Action | Operation | Description |
| --- | --- | --- |
| [List Reject Reasons](actions/list-reject-reasons.md) | read | Retrieves reject reasons from Track-POD. |

### Route

| Action | Operation | Description |
| --- | --- | --- |
| [Add Route](actions/add-route.md) | create | Creates a new route in Track-POD. |
| [Delete Route By Code](actions/delete-route-by-code.md) | delete | Deletes an existing route from Track-POD by code. |
| [Delete Route By Id](actions/delete-route-by-id.md) | delete | Deletes an existing route from Track-POD by ID. |
| [Get Route By Code](actions/get-route-by-code.md) | read | Retrieves a route from Track-POD by code. |
| [Get Route By Id](actions/get-route-by-id.md) | read | Retrieves a route from Track-POD by ID. |
| [Get Route Track By Code](actions/get-route-track-by-code.md) | read | Retrieves route tracking details from Track-POD by code. |
| [Get Route Track By Id](actions/get-route-track-by-id.md) | read | Retrieves route tracking details from Track-POD by ID. |
| [List Routes By Date](actions/list-routes-by-date.md) | read | Retrieves routes from Track-POD by date. |

### Vehicle

| Action | Operation | Description |
| --- | --- | --- |
| [Add Vehicle](actions/add-vehicle.md) | create | Creates a new vehicle in Track-POD. |
| [Delete Vehicle By Id](actions/delete-vehicle-by-id.md) | delete | Deletes an existing vehicle from Track-POD by ID. |
| [Get Vehicle By Id](actions/get-vehicle-by-id.md) | read | Retrieves a vehicle from Track-POD by ID. |
| [List Vehicles](actions/list-vehicles.md) | read | Retrieves vehicles from Track-POD. |
| [Update Vehicle](actions/update-vehicle.md) | update | Updates an existing vehicle in Track-POD. |

