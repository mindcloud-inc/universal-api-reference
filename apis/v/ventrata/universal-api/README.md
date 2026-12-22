# <img src="https://images.mindcloud.co/apps/icons/ventrata_1774898407632.png" alt="Ventrata logo" width="28" height="28"> Ventrata: Universal API

Manage Ventrata OCTO suppliers, products, availability, bookings, and orders from the public reseller API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ventrata/latest
- **Category:** Commerce
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ventrata.com
- **Vendor API docs:** https://docs.ventrata.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Capabilities](actions/list-capabilities.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ventrata/actions/list-capabilities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Get Availability](actions/get-availability.md) | read | Retrieves availability from Ventrata. |
| [Get Availability Calendar](actions/get-availability-calendar.md) | read | Retrieves availability calendar data from Ventrata. |
| [Get Batch Availability](actions/get-batch-availability.md) | read | Retrieves batch availability from Ventrata. |
| [Get Batch Availability Calendar](actions/get-batch-availability-calendar.md) | read | Retrieves batch availability calendar data from Ventrata. |

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Booking](actions/cancel-booking.md) | delete | Cancels an existing booking in Ventrata. |
| [Confirm Booking](actions/confirm-booking.md) | update | Confirms an existing booking in Ventrata. |
| [Create and Confirm Booking](actions/create-and-confirm-booking.md) | create | Creates and confirms a booking in Ventrata. |
| [Create Booking](actions/create-booking.md) | create | Creates a new booking in Ventrata. |
| [Extend Reservation](actions/extend-reservation.md) | update | Extends an existing reservation in Ventrata. |
| [Get Booking](actions/get-booking.md) | read | Retrieves a booking from Ventrata. |
| [List Bookings](actions/list-bookings.md) | read | Retrieves bookings from Ventrata. |
| [Notify Booking](actions/notify-booking.md) | update | Sends notifications for a booking in Ventrata. |
| [Preview Booking Rebook](actions/preview-booking-rebook.md) | update | Previews an existing booking rebook in Ventrata. |
| [Preview Booking Update](actions/preview-booking-update.md) | update | Previews an existing booking update in Ventrata. |
| [Rebook Booking](actions/rebook-booking.md) | update | Rebooks an existing booking in Ventrata. |
| [Update Booking](actions/update-booking.md) | update | Updates an existing booking in Ventrata. |

### Capability

| Action | Operation | Description |
| --- | --- | --- |
| [List Capabilities](actions/list-capabilities.md) | read | Retrieves capabilities from Ventrata. |

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Who Am I](actions/who-am-i.md) | read | Retrieves reseller connection details from Ventrata. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Confirm Order](actions/confirm-order.md) | update | Confirms an existing order in Ventrata. |
| [Create Order](actions/create-order.md) | create | Creates a new order in Ventrata. |
| [Delete Order](actions/delete-order.md) | delete | Deletes an existing order from Ventrata. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Ventrata. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Ventrata. |
| [Notify Order](actions/notify-order.md) | update | Sends notifications for an order in Ventrata. |
| [Preview Order Update](actions/preview-order-update.md) | update | Previews an existing order update in Ventrata. |
| [Update Order](actions/update-order.md) | update | Updates an existing order in Ventrata. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Ventrata. |
| [List Products](actions/list-products.md) | read | Retrieves products from Ventrata. |

### Supplier

| Action | Operation | Description |
| --- | --- | --- |
| [Get Supplier](actions/get-supplier.md) | read | Retrieves a supplier from Ventrata. |
| [List Suppliers](actions/list-suppliers.md) | read | Retrieves suppliers from Ventrata. |

