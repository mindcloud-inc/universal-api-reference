# <img src="https://images.mindcloud.co/apps/icons/bokun_1774536652737.png" alt="Bokun logo" width="28" height="28"> Bokun: Universal API

Bokun signed REST API integration using Bokun access key and secret key authentication for official REST endpoints.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bokun/latest
- **Category:** Productivity / Scheduling
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://bokun.io
- **Vendor API docs:** https://api-docs.bokun.dev/rest-v2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Time Zones](actions/list-time-zones.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bokun/actions/list-time-zones/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Availability

| Action | Operation | Description |
| --- | --- | --- |
| [List Experience Availability](actions/list-experience-availability.md) | read | Retrieves availability for an experience product from Bokun. |
| [List Experience Availability Statistics](actions/list-experience-availability-statistics.md) | read | Retrieves availability statistics for an experience product from Bokun. |
| [List Experience Closeouts](actions/list-experience-closeouts.md) | read | Retrieves availability closeouts for an experience product from Bokun. |

### Bookings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Booking Audit Trail](actions/get-booking-audit-trail.md) | read | Retrieves audit trail records for a booking from Bokun. |
| [Get Booking Payments](actions/get-booking-payments.md) | read | Retrieves customer payments for a booking from Bokun. |
| [List Experience Booking Notes](actions/list-experience-booking-notes.md) | read | Retrieves notes for an experience booking from Bokun. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer by ID from Bokun. |

### Experiences

| Action | Operation | Description |
| --- | --- | --- |
| [List Experience IDs](actions/list-experience-ids.md) | read | Retrieves owned experience product IDs from Bokun. |

### General

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read | Retrieves supported country records from Bokun. |
| [List Time Zones](actions/list-time-zones.md) | read | Retrieves supported time zones from Bokun. |

### Pricing

| Action | Operation | Description |
| --- | --- | --- |
| [Get Price Schedule](actions/get-price-schedule.md) | read | Retrieves a price schedule by ID from Bokun. |
| [Get Pricing Category](actions/get-pricing-category.md) | read | Retrieves a pricing category by ID from Bokun. |
| [Get Promo Code](actions/get-promo-code.md) | read | Retrieves a promo code by ID from Bokun. |
| [Get Tax](actions/get-tax.md) | read | Retrieves a tax by ID from Bokun. |
| [List Cancellation Policies](actions/list-cancellation-policies.md) | read | Retrieves cancellation policies from the current Bokun vendor. |
| [List Price Catalogs](actions/list-price-catalogs.md) | read | Retrieves price catalogs owned by the current Bokun vendor. |
| [List Price Schedules](actions/list-price-schedules.md) | read | Retrieves price schedules from the current Bokun vendor. |
| [List Pricing Categories](actions/list-pricing-categories.md) | read | Retrieves pricing categories from the current Bokun vendor. |
| [List Promo Codes](actions/list-promo-codes.md) | read | Retrieves promo codes from the current Bokun vendor. |
| [List Taxes](actions/list-taxes.md) | read | Retrieves taxes owned by the current Bokun vendor. |

### Resources

| Action | Operation | Description |
| --- | --- | --- |
| [Get Resource](actions/get-resource.md) | read | Retrieves a resource by ID from Bokun. |
| [Get Resource Pool](actions/get-resource-pool.md) | read | Retrieves a resource pool by ID from Bokun. |
| [List Resource Pools](actions/list-resource-pools.md) | read | Retrieves resource pool records from Bokun. |
| [List Resources](actions/list-resources.md) | read | Retrieves resources and capacity details from Bokun. |

