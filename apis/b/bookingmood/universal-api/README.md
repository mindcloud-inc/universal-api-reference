# <img src="https://images.mindcloud.co/apps/icons/bookingmood_1774292262029.png" alt="Bookingmood logo" width="28" height="28"> Bookingmood: Universal API

Manage bookings, calendars, guests, payments, and rental websites

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bookingmood/latest
- **Category:** Productivity / Scheduling
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.bookingmood.com
- **Vendor API docs:** https://www.bookingmood.com/en-US/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Products](actions/list-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bookingmood/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Query Availability](actions/query-availability.md) | read | Retrieves long-range availability for multiple Bookingmood products. |
| [Search Availability](actions/search-availability.md) | read | Finds Bookingmood product availability by interval, occupancy, and attribute options. |

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Book](actions/book.md) | create | Creates a booking in Bookingmood from product, interval, occupancy, and form values. |
| [Delete Bookings](actions/delete-bookings.md) | delete | Deletes booking records from the Bookingmood API. |
| [List Bookings](actions/list-bookings.md) | read | Retrieves booking records from the Bookingmood API. |
| [Update Bookings](actions/update-bookings.md) | update | Updates booking records in the Bookingmood API. |

### Calendar Event

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Calendar Events](actions/delete-calendar-events.md) | delete | Deletes calendar event records from the Bookingmood API. |
| [List Calendar Events](actions/list-calendar-events.md) | read | Retrieves calendar event records from the Bookingmood API. |
| [Update Calendar Events](actions/update-calendar-events.md) | update | Updates calendar event records in the Bookingmood API. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in the Bookingmood API. |
| [Delete Contacts](actions/delete-contacts.md) | delete | Deletes contact records from the Bookingmood API. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contact records from the Bookingmood API. |
| [Update Contacts](actions/update-contacts.md) | update | Updates contact records in the Bookingmood API. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in the Bookingmood API. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoice records from the Bookingmood API. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Messages](actions/list-messages.md) | read | Retrieves messages scheduled or sent to Bookingmood guests. |

### Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment](actions/create-payment.md) | create | Creates a new payment in the Bookingmood API. |
| [List Payments](actions/list-payments.md) | read | Retrieves payment records from the Bookingmood API. |
| [Update Payments](actions/update-payments.md) | update | Updates payment records in the Bookingmood API. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in the Bookingmood API. |
| [Delete Products](actions/delete-products.md) | delete | Deletes product records from the Bookingmood API. |
| [List Products](actions/list-products.md) | read | Retrieves product records from the Bookingmood API. |
| [Update Products](actions/update-products.md) | update | Updates product records in the Bookingmood API. |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [List Sites](actions/list-sites.md) | read | Retrieves site records from the Bookingmood API. |

