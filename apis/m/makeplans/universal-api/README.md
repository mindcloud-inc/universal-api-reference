# <img src="https://images.mindcloud.co/apps/icons/make-plans-red-web-500x500px-in-box_1778089204390.png" alt="Makeplans logo" width="28" height="28"> Makeplans: Universal API

Scheduling and booking platform for appointments, classes, events, customers, resources, services, coupons, gift cards, orders, and account settings.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/makeplans/latest
- **Category:** Productivity / Scheduling
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://makeplans.com
- **Vendor API docs:** https://developer.makeplans.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Services](actions/list-services.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/makeplans/actions/list-services/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Booking](actions/cancel-booking.md) | update | Cancels an existing booking in Makeplans. |
| [Create Booking](actions/create-booking.md) | create | Creates a new booking in Makeplans. |
| [Get Booking](actions/get-booking.md) | read | Retrieves a booking from Makeplans. |
| [List Bookings](actions/list-bookings.md) | read | Retrieves bookings from Makeplans. |
| [Update Booking](actions/update-booking.md) | update | Updates an existing booking in Makeplans. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from Makeplans. |

### Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create | Creates a new event in Makeplans. |
| [Get Event](actions/get-event.md) | read | Retrieves an event from Makeplans. |
| [List Events](actions/list-events.md) | read | Retrieves events from Makeplans. |
| [Update Event](actions/update-event.md) | update | Updates an existing event in Makeplans. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Makeplans. |

### Person

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person](actions/create-person.md) | create | Creates a new person in Makeplans. |
| [Get Person](actions/get-person.md) | read | Retrieves a person from Makeplans. |
| [List People](actions/list-people.md) | read | Retrieves people from Makeplans. |
| [Update Person](actions/update-person.md) | update | Updates an existing person in Makeplans. |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Create Resource](actions/create-resource.md) | create | Creates a new resource in Makeplans. |
| [Get Resource](actions/get-resource.md) | read | Retrieves a resource from Makeplans. |
| [List Resources](actions/list-resources.md) | read | Retrieves resources from Makeplans. |
| [Update Resource](actions/update-resource.md) | update | Updates an existing resource in Makeplans. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [Create Service](actions/create-service.md) | create | Creates a new service in Makeplans. |
| [Get Service](actions/get-service.md) | read | Retrieves a service from Makeplans. |
| [List Services](actions/list-services.md) | read | Retrieves services from Makeplans. |
| [Update Service](actions/update-service.md) | update | Updates an existing service in Makeplans. |

### Slot

| Action | Operation | Description |
| --- | --- | --- |
| [List Service Slots](actions/list-service-slots.md) | read | Retrieves available service slots from Makeplans. |

