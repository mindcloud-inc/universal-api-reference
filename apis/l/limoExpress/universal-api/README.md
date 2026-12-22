# <img src="https://images.mindcloud.co/apps/icons/limo-express_1775146198162.png" alt="LimoExpress logo" width="28" height="28"> LimoExpress: Universal API

LimoExpress dispatch and booking platform API for bookings, vehicles, clients, invoices, and related transportation operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/limoExpress/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 39
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.limoexpress.me/
- **Vendor API docs:** https://api.limoexpress.me/api/docs/v1

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Booking Statuses](actions/list-booking-statuses.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/limoExpress/actions/list-booking-statuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (39)

### Booking

| Action | Operation | Description |
| --- | --- | --- |
| [Create Booking](actions/create-booking.md) | create | Creates a new booking in LimoExpress. |
| [Create Booking from Website](actions/create-booking-from-website.md) | create | Creates a website booking in LimoExpress. |
| [List Bookings](actions/list-bookings.md) | read | Retrieves bookings from the LimoExpress organization. |
| [Mark Booking As Confirmed](actions/mark-booking-as-confirmed.md) | update | Marks a booking as confirmed in LimoExpress. |
| [Mark Booking As Paid](actions/mark-booking-as-paid.md) | update | Marks a booking as paid in LimoExpress. |
| [Update Booking](actions/update-booking.md) | update | Updates an existing booking in LimoExpress. |

### Booking Offer

| Action | Operation | Description |
| --- | --- | --- |
| [List Booking Offers](actions/list-booking-offers.md) | read | Retrieves booking offers from the LimoExpress organization. |
| [Mark Booking Offer As Paid](actions/mark-booking-offer-as-paid.md) | update | Marks a booking offer as paid in LimoExpress. |

### Booking Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Booking Statuses](actions/list-booking-statuses.md) | read | Retrieves booking statuses from the LimoExpress organization. |

### Booking Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Booking Types](actions/list-booking-types.md) | read | Retrieves booking types from the LimoExpress organization. |

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a new client in LimoExpress. |
| [Delete Client](actions/delete-client.md) | delete | Deletes an existing client from LimoExpress. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from the LimoExpress organization. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in LimoExpress. |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read | Retrieves countries from the LimoExpress platform. |

### Currency

| Action | Operation | Description |
| --- | --- | --- |
| [Add Currency](actions/add-currency.md) | create | Adds a currency to the LimoExpress organization. |
| [List All Currencies](actions/list-all-currencies.md) | read | Retrieves all currencies from the LimoExpress platform. |
| [List Currencies](actions/list-currencies.md) | read | Retrieves organization currencies from the LimoExpress platform. |
| [Remove Currency](actions/remove-currency.md) | delete | Removes a currency from the LimoExpress organization. |

### Expense

| Action | Operation | Description |
| --- | --- | --- |
| [List Expenses](actions/list-expenses.md) | read | Retrieves expenses from the LimoExpress organization. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from the LimoExpress organization. |
| [Mark Invoice As Paid](actions/mark-invoice-as-paid.md) | update |  |

### Passenger

| Action | Operation | Description |
| --- | --- | --- |
| [List Passengers](actions/list-passengers.md) | read | Retrieves passengers from the LimoExpress organization. |

### Payment Method

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payment Method](actions/create-payment-method.md) | create | Creates a new payment method in LimoExpress. |
| [Delete Payment Method](actions/delete-payment-method.md) | delete | Deletes an existing payment method from LimoExpress. |
| [List Payment Methods](actions/list-payment-methods.md) | read | Retrieves payment methods from the LimoExpress organization. |
| [Update Payment Method](actions/update-payment-method.md) | update | Updates an existing payment method in LimoExpress. |

### Pricing

| Action | Operation | Description |
| --- | --- | --- |
| [Get Extra Fees Pricing](actions/get-extra-fees-pricing.md) | read | Retrieves extra fee pricing in LimoExpress by currency and vehicle class. |
| [Get Pricing](actions/get-pricing.md) | read | Retrieves pricing for coordinates in LimoExpress. |
| [Get Pricing By Vehicle Classes](actions/get-pricing-by-vehicle-classes.md) | read | Retrieves pricing by vehicle class in LimoExpress. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from the LimoExpress organization. |

### Vehicle

| Action | Operation | Description |
| --- | --- | --- |
| [Create Vehicle](actions/create-vehicle.md) | create | Creates a new vehicle in LimoExpress. |
| [Delete Vehicle](actions/delete-vehicle.md) | delete | Deletes an existing vehicle from LimoExpress. |
| [List Vehicles](actions/list-vehicles.md) | read | Retrieves vehicles from the LimoExpress organization. |
| [Update Vehicle](actions/update-vehicle.md) | update | Updates an existing vehicle in LimoExpress. |

### Vehicle Class

| Action | Operation | Description |
| --- | --- | --- |
| [Create Vehicle Class](actions/create-vehicle-class.md) | create | Creates a new vehicle class in LimoExpress. |
| [Delete Vehicle Class](actions/delete-vehicle-class.md) | delete | Deletes an existing vehicle class from LimoExpress. |
| [List Vehicle Classes](actions/list-vehicle-classes.md) | read | Retrieves vehicle classes from the LimoExpress organization. |
| [Update Vehicle Class](actions/update-vehicle-class.md) | update | Updates an existing vehicle class in LimoExpress. |

