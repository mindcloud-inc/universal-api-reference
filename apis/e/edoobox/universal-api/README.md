# <img src="https://images.mindcloud.co/apps/icons/unnamed-7_1774457606839.png" alt="Edoobox logo" width="28" height="28"> Edoobox: Universal API

Manage edoobox offers and bookings.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/edoobox/latest
- **Category:** Marketing / Events & Webinars
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.edoobox.com
- **Vendor API docs:** https://api.docs.edoobox.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Booking](actions/get-booking.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/edoobox/actions/get-booking/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bookingId": "booking_example"
  }
}'
```

## Actions (30)

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Create Booking](actions/create-booking.md) | create | Creates a new booking in Edoobox. |
| [Get Booking](actions/get-booking.md) | read | Retrieves details for a booking from Edoobox. |
| [List Bookings](actions/list-bookings.md) | read | Retrieves a list of bookings from Edoobox. |

### Booking Cancellation

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Booking](actions/cancel-booking.md) | update | Cancels an existing booking in Edoobox. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/create-category.md) | create | Creates a new category in Edoobox. |
| [Delete Category](actions/delete-category.md) | delete | Deletes an existing category from Edoobox. |
| [Get Category](actions/get-category.md) | read | Retrieves details for a category from Edoobox. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read | Retrieves a list of categories from Edoobox. |
| [Update Category](actions/update-category.md) | update | Updates an existing category in Edoobox. |

### Category Dashboard

| Action | Operation | Description |
| --- | --- | --- |
| [Get Category Dashboard](actions/get-category-dashboard.md) | read | Retrieves a category dashboard from Edoobox. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates a new invoice in Edoobox. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves details for an invoice from Edoobox. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves a list of invoices from Edoobox. |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [Create Note](actions/create-note.md) | create | Creates a new note in Edoobox. |
| [List Notes](actions/list-notes.md) | read | Retrieves a list of notes from Edoobox. |

### Offer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Offer](actions/create-offer.md) | create | Creates a new offer in Edoobox. |
| [Get Offer](actions/get-offer.md) | read | Retrieves details for an offer from Edoobox. |
| [List Offers](actions/list-offers.md) | read | Retrieves a list of offers from Edoobox. |
| [Update Offer](actions/update-offer.md) | update | Updates an existing offer in Edoobox. |

### Offers

| Action | Operation | Description |
| --- | --- | --- |
| [Copy Offer](actions/copy-offer.md) | create | Copies an existing offer in Edoobox, with or without dates. |
| [Delete Offer](actions/delete-offer.md) | delete | Deletes an existing offer from Edoobox. |

### Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [List Transactions](actions/list-transactions.md) | read | Retrieves a list of transactions from Edoobox. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Delete User](actions/delete-user.md) | delete | Deletes an existing user from Edoobox. |
| [Get User Dashboard](actions/get-user-dashboard.md) | read | Retrieves a user dashboard from Edoobox. |
| [Update User](actions/update-user.md) | update | Updates an existing user in Edoobox. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create User](actions/create-user.md) | create | Creates a new user in Edoobox. |
| [Get User](actions/get-user.md) | read | Retrieves details for a user from Edoobox. |
| [List Users](actions/list-users.md) | read | Retrieves a list of users from Edoobox. |

### Vat

| Action | Operation | Description |
| --- | --- | --- |
| [Get Vat](actions/get-vat.md) | read | Retrieves details for a VAT rate from Edoobox. |
| [List Vats](actions/list-vats.md) | read | Retrieves a list of VAT rates from Edoobox. |

