# <img src="https://images.mindcloud.co/apps/icons/saastic_1776787876420.png" alt="Saastic logo" width="28" height="28"> Saastic: Universal API

Saastic helps teams collect customer reviews, send review requests by email or SMS, manage locations and customer feedback, and export reviews through the More Good Reviews REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/saastic/latest
- **Category:** Support / Customer Success
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://moregoodreviews.com
- **Vendor API docs:** https://docs.moregoodreviews.com/platform/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Customers](actions/list-customers.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/saastic/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Charge

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Charge](actions/create-customer-charge.md) | create | Creates a customer charge in Saastic. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create or Update Customer](actions/create-or-update-customer.md) | create | Creates or updates a customer in Saastic. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Saastic. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Create Location](actions/create-location.md) | create | Creates a new location in Saastic. |
| [Update Location](actions/update-location.md) | update | Updates an existing location in Saastic. |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [List Customer Messages](actions/list-customer-messages.md) | read | Retrieves messages for a customer from Saastic. |

### Review

| Action | Operation | Description |
| --- | --- | --- |
| [List Customer Reviews](actions/list-customer-reviews.md) | read | Retrieves reviews for a customer from Saastic. |
| [List Reviews](actions/list-reviews.md) | read | Retrieves reviews from Saastic. |

### Review Request

| Action | Operation | Description |
| --- | --- | --- |
| [Create Review Request](actions/create-review-request.md) | create | Creates a review request in Saastic. |

