# <img src="https://images.mindcloud.co/apps/icons/smart-routes_1774456975779.png" alt="SmartRoutes logo" width="28" height="28"> SmartRoutes: Universal API

Plan routes, dispatch drivers, track deliveries, and capture proof

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/smartRoutes/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 22
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://smartroutes.io/
- **Vendor API docs:** https://api.smartroutes.io/v2/docs/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Customers](actions/list-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartRoutes/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (22)

### Booking Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Check Booking Availability](actions/check-booking-availability.md) | read |  |

### Capacity

| Action | Operation | Description |
| --- | --- | --- |
| [List Capacities](actions/list-capacities.md) | read |  |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Fields](actions/list-custom-fields.md) | read |  |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read |  |
| [List Customers](actions/list-customers.md) | read |  |
| [Update Customer](actions/update-customer.md) | update |  |

### Notification Task

| Action | Operation | Description |
| --- | --- | --- |
| [List Notification Tasks](actions/list-notification-tasks.md) | read |  |

### Notification Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Notification Templates](actions/list-notification-templates.md) | read |  |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Order By Number](actions/delete-order-by-number.md) | delete |  |
| [Get Order](actions/get-order.md) | read |  |
| [List Orders](actions/list-orders.md) | read |  |
| [Update Order](actions/update-order.md) | update |  |

### Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Get Plan](actions/get-plan.md) | read |  |
| [List Plans](actions/list-plans.md) | read |  |

### Route

| Action | Operation | Description |
| --- | --- | --- |
| [List Routes](actions/list-routes.md) | read |  |

### Third Party

| Action | Operation | Description |
| --- | --- | --- |
| [List Third Parties](actions/list-third-parties.md) | read |  |

### Vehicle

| Action | Operation | Description |
| --- | --- | --- |
| [Create Vehicle](actions/create-vehicle.md) | create |  |
| [Delete Vehicle](actions/delete-vehicle.md) | delete |  |
| [Get Vehicle](actions/get-vehicle.md) | read |  |
| [List Vehicles](actions/list-vehicles.md) | read |  |
| [Update Vehicle](actions/update-vehicle.md) | update |  |

### Zone Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Zone Groups](actions/list-zone-groups.md) | read |  |

