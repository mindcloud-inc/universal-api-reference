# <img src="https://images.mindcloud.co/apps/icons/cituro-icon-filled-256_1774377237449.png" alt="Cituro logo" width="28" height="28"> Cituro: Universal API

Cituro is a cloud appointment booking and scheduling platform for businesses that manage bookings, customers, ratings, and related workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cituro/latest
- **Category:** Productivity / Scheduling
- **Actions:** 18
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.cituro.com
- **Vendor API docs:** https://www.cituro.com/help/developers-corner/schnittstellen

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Appointment](actions/get-appointment.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cituro/actions/get-appointment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appointmentId": "string"
  }
}'
```

## Actions (18)

### Appointment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Appointment](actions/get-appointment.md) | read | Retrieves an appointment record from Cituro. |
| [List Appointments](actions/list-appointments.md) | read | Retrieves a list of appointments from Cituro. |

### Coupon

| Action | Operation | Description |
| --- | --- | --- |
| [Get Coupon](actions/get-coupon.md) | read | Retrieves a coupon record from Cituro. |
| [List Coupons](actions/list-coupons.md) | read | Retrieves a list of coupons from Cituro. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer record from Cituro. |
| [List Customers](actions/list-customers.md) | read | Retrieves a list of customers from Cituro. |
| [Search Customers](actions/search-customers.md) | read | Finds matching customer records in Cituro. |

### Discount

| Action | Operation | Description |
| --- | --- | --- |
| [Get Discount](actions/get-discount.md) | read | Retrieves a discount record from Cituro. |
| [List Discounts](actions/list-discounts.md) | read | Retrieves a list of discounts from Cituro. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Get Location](actions/get-location.md) | read | Retrieves a location record from Cituro. |
| [List Locations](actions/list-locations.md) | read | Retrieves a list of locations from Cituro. |

### Rating

| Action | Operation | Description |
| --- | --- | --- |
| [List Ratings](actions/list-ratings.md) | read | Retrieves a list of ratings from Cituro. |

### Rating Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Ratings Summary](actions/get-ratings-summary.md) | read | Retrieves the ratings summary from Cituro. |

### Resource

| Action | Operation | Description |
| --- | --- | --- |
| [Get Resource](actions/get-resource.md) | read | Retrieves a resource record from Cituro. |
| [List Resources](actions/list-resources.md) | read | Retrieves a list of resources from Cituro. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [Get Service](actions/get-service.md) | read | Retrieves a service record from Cituro. |
| [List Services](actions/list-services.md) | read | Retrieves a list of services from Cituro. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Cituro. |

