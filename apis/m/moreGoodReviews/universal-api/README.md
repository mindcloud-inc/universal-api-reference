# <img src="https://images.mindcloud.co/apps/icons/more-good-reviews_1774558583993.png" alt="More Good Reviews logo" width="28" height="28"> More Good Reviews: Universal API

More Good Reviews helps businesses collect customer reviews, send review requests by email or SMS, manage locations and customer feedback, and export reviews through a REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/moreGoodReviews/latest
- **Category:** Support / Customer Success
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://moregoodreviews.com
- **Vendor API docs:** https://docs.moregoodreviews.com/platform/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Customers](actions/list-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moreGoodReviews/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Charge

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Charge](actions/create-customer-charge.md) | create | Creates a customer charge in More Good Reviews. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Customer](actions/create-or-update-customer.md) | create | Creates a customer in More Good Reviews. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from More Good Reviews. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Create Location](actions/create-location.md) | create | Creates a location in More Good Reviews. |
| [Update Location](actions/update-location.md) | update | Updates a location in More Good Reviews. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Customer Messages](actions/list-customer-messages.md) | read | Retrieves messages for a customer in More Good Reviews. |
| [List Messages](actions/list-messages.md) | read | Retrieves messages from More Good Reviews. |

### Review

| Action | Operation | Description |
| --- | --- | --- |
| [List Customer Reviews](actions/list-customer-reviews.md) | read | Retrieves reviews for a customer in More Good Reviews. |
| [List Reviews](actions/list-reviews.md) | read | Retrieves reviews from More Good Reviews. |

### Review Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Review Request](actions/create-review-request.md) | create | Creates a review request in More Good Reviews. |

