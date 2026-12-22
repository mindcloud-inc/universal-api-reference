# <img src="https://images.mindcloud.co/apps/icons/checkout-page_1774025017166.png" alt="Checkout Page logo" width="28" height="28"> Checkout Page: Universal API

Manage checkout pages, forms, events, customers, payments, subscriptions, coupons, products, and ticket operations in Checkout Page.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/checkoutPage/latest
- **Category:** Commerce
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://checkoutpage.com
- **Vendor API docs:** https://checkoutpage.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Checkout Pages](actions/list-checkout-pages.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/checkoutPage/actions/list-checkout-pages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Bookings

| Action | Operation | Description |
| --- | --- | --- |
| [List Bookings](actions/list-bookings.md) | read | Retrieves bookings from Checkout Page. |

### Checkout Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Checkout Page](actions/archive-checkout-page.md) | delete | Archives a checkout page in Checkout Page. |
| [Create Checkout Page](actions/create-checkout-page.md) | create | Creates a checkout page in Checkout Page. |
| [Create Field For Checkout Page](actions/create-field-for-checkout-page.md) | create | Creates a field for a checkout page in Checkout Page. |
| [Get Checkout Page](actions/get-checkout-page.md) | read | Retrieves a checkout page from Checkout Page. |
| [List Checkout Pages](actions/list-checkout-pages.md) | read | Retrieves checkout pages from Checkout Page. |
| [List Fields For Checkout Page](actions/list-fields-for-checkout-page.md) | read | Retrieves fields for a checkout page in Checkout Page. |
| [Update Checkout Page](actions/update-checkout-page.md) | update | Updates a checkout page in Checkout Page. |
| [Update Field For Checkout Page](actions/update-field-for-checkout-page.md) | update | Updates a field for a checkout page in Checkout Page. |

### Coupons

| Action | Operation | Description |
| --- | --- | --- |
| [Create Coupon](actions/create-coupon.md) | create | Creates a coupon in Checkout Page. |
| [List Coupons](actions/list-coupons.md) | read | Retrieves coupons from Checkout Page. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Details](actions/get-customer-details.md) | read | Retrieves customer details from Checkout Page. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Checkout Page. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event](actions/create-event.md) | create | Creates a event in Checkout Page. |
| [Create Field For Event](actions/create-field-for-event.md) | create | Creates a field for an event in Checkout Page. |
| [Get Event](actions/get-event.md) | read | Retrieves a event from Checkout Page. |
| [List Events](actions/list-events.md) | read | Retrieves events from Checkout Page. |
| [List Fields For Event](actions/list-fields-for-event.md) | read | Retrieves fields for an event in Checkout Page. |
| [Update Event](actions/update-event.md) | update | Updates a event in Checkout Page. |
| [Update Field For Event](actions/update-field-for-event.md) | update | Updates a field for an event in Checkout Page. |

### Forms

| Action | Operation | Description |
| --- | --- | --- |
| [Create Field For Form](actions/create-field-for-form.md) | create | Creates a field for a form in Checkout Page. |
| [Create Form](actions/create-form.md) | create | Creates a form in Checkout Page. |
| [Get Form](actions/get-form.md) | read | Retrieves a form from Checkout Page. |
| [List Fields For Form](actions/list-fields-for-form.md) | read | Retrieves fields for a form in Checkout Page. |
| [List Forms](actions/list-forms.md) | read | Retrieves forms from Checkout Page. |
| [Update Field For Form](actions/update-field-for-form.md) | update | Updates a field for a form in Checkout Page. |
| [Update Form](actions/update-form.md) | update | Updates a form in Checkout Page. |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [List Payments](actions/list-payments.md) | read | Retrieves payments from Checkout Page. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Checkout Page. |
| [Update Product](actions/update-product.md) | update | Updates a product in Checkout Page. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscriptions from Checkout Page. |

### Ticket Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ticket Group](actions/create-ticket-group.md) | create | Creates a ticket group in Checkout Page. |
| [Get Ticket Group](actions/get-ticket-group.md) | read | Retrieves a ticket group from Checkout Page. |
| [List Ticket Groups](actions/list-ticket-groups.md) | read | Retrieves ticket groups from Checkout Page. |
| [Update Ticket Group](actions/update-ticket-group.md) | update | Updates a ticket group in Checkout Page. |

### Ticket Types

| Action | Operation | Description |
| --- | --- | --- |
| [Create Ticket Type](actions/create-ticket-type.md) | create | Creates a ticket type in Checkout Page. |
| [Get Ticket Type](actions/get-ticket-type.md) | read | Retrieves a ticket type from Checkout Page. |
| [List Ticket Types](actions/list-ticket-types.md) | read | Retrieves ticket types from Checkout Page. |
| [Update Ticket Type](actions/update-ticket-type.md) | update | Updates a ticket type in Checkout Page. |

### Tickets

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Ticket](actions/validate-ticket.md) | read | Validates a ticket in Checkout Page by QR code. |

