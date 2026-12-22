# <img src="https://images.mindcloud.co/apps/icons/launch27_1773680235668.png" alt="Launch27 logo" width="28" height="28"> Launch27: Universal API

Manage bookings, quotes, services, and customer scheduling

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/launch27/latest
- **Category:** Productivity / Scheduling
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.launch27.com/
- **Vendor API docs:** https://api.launch27.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get General Settings](actions/get-general-settings.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/launch27/actions/get-general-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Billing Authorization

| Action | Operation | Description |
| --- | --- | --- |
| [Authorize Billing Charge](actions/authorize-billing-charge.md) | update | Authorizes a billing charge in Launch27. |

### Billing Setup Intent

| Action | Operation | Description |
| --- | --- | --- |
| [Get Billing Setup Intent](actions/get-billing-setup-intent.md) | read | Retrieves a billing setup intent from Launch27. |

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Create Booking](actions/create-booking.md) | create | Creates a new booking in Launch27. |

### Booking Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Estimate Booking Price](actions/estimate-booking-price.md) | read | Retrieves a booking price estimate from Launch27. |

### Booking Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get Booking Form](actions/get-booking-form.md) | read | Retrieves a booking form from Launch27. |

### Booking Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Get Booking Quote](actions/get-booking-quote.md) | read | Retrieves a booking quote from Launch27. |

### Booking Spot Day

| Action | Operation | Description |
| --- | --- | --- |
| [List Booking Spots](actions/list-booking-spots.md) | read | Retrieves available booking spots from Launch27. |

### Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Booking Custom Fields](actions/list-booking-custom-fields.md) | read | Retrieves booking custom fields from Launch27. |

### Frequency

| Action | Operation | Description |
| --- | --- | --- |
| [List Booking Frequencies](actions/list-booking-frequencies.md) | read | Retrieves booking frequencies from Launch27. |

### Fspay Payment Method

| Action | Operation | Description |
| --- | --- | --- |
| [Exchange FSPay Payment Account](actions/exchange-fspay-payment-account.md) | update | Exchanges an FSPay payment account in Launch27. |

### Fspay Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get FSPay Token](actions/get-fspay-token.md) | read | Retrieves an FSPay token from Launch27. |

### General Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get General Settings](actions/get-general-settings.md) | read | Retrieves general settings from Launch27. |

### Gift Card

| Action | Operation | Description |
| --- | --- | --- |
| [Purchase Gift Card](actions/purchase-gift-card.md) | create | Creates a new gift card purchase in Launch27. |

### Gift Card Discount

| Action | Operation | Description |
| --- | --- | --- |
| [Check Gift Card Discount](actions/check-gift-card-discount.md) | read | Checks a gift card discount in Launch27. |

### Invite Teams Policy

| Action | Operation | Description |
| --- | --- | --- |
| [Get Invite Teams Policy](actions/get-invite-teams-policy.md) | read | Retrieves an invite teams policy from Launch27. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Search Booking Location](actions/search-booking-location.md) | read | Finds a booking location in Launch27. |

### Location Policy

| Action | Operation | Description |
| --- | --- | --- |
| [Get Location Policy](actions/get-location-policy.md) | read | Retrieves a location policy from Launch27. |

### Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Create Quote](actions/create-quote.md) | create | Creates a new quote in Launch27. |

### Quote Custom Field

| Action | Operation | Description |
| --- | --- | --- |
| [Get Quote Custom Fields](actions/get-quote-custom-fields.md) | read | Retrieves quote custom fields from Launch27. |

### Quote Form

| Action | Operation | Description |
| --- | --- | --- |
| [Get Quote Form](actions/get-quote-form.md) | read | Retrieves a quote form from Launch27. |

### Recurring Policy

| Action | Operation | Description |
| --- | --- | --- |
| [Get Recurring Policy](actions/get-recurring-policy.md) | read | Retrieves a recurring policy from Launch27. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [List Booking Services](actions/list-booking-services.md) | read | Retrieves booking services from Launch27. |

### Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Settings](actions/get-settings.md) | read | Retrieves settings from Launch27. |

