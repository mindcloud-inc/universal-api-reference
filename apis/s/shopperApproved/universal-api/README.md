# <img src="https://images.mindcloud.co/apps/icons/icon-256x256_1774444002759.png" alt="Shopper Approved logo" width="28" height="28"> Shopper Approved: Universal API

Pull reviews, product reviews, and aggregate ratings

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/shopperApproved/latest
- **Category:** Commerce
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.shopperapproved.com/
- **Vendor API docs:** https://api.shopperapproved.com/ui/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Reviews](actions/list-reviews.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shopperApproved/actions/list-reviews/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (9)

### Product Aggregate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Aggregate Statistics](actions/get-product-aggregate-statistics.md) | read | Retrieves product aggregate statistics from Shopper Approved. |
| [Get Product Aggregate Statistics by Product ID](actions/get-product-aggregate-statistics-by-product-id.md) | read | Retrieves product aggregate statistics from Shopper Approved by product ID. |

### Product Review

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Reviews](actions/list-product-reviews.md) | read | Retrieves product reviews from Shopper Approved. |
| [List Product Reviews by Product or Parent ID](actions/list-product-reviews-by-product-or-parent-id.md) | read | Retrieves product reviews from Shopper Approved by product ID. |

### Review

| Action | Operation | Description |
| --- | --- | --- |
| [Create Review Entry](actions/create-review-entry.md) | create | Creates a new review entry in Shopper Approved. |
| [Get Review](actions/get-review.md) | read | Retrieves a review from Shopper Approved by ID. |
| [List Reviews](actions/list-reviews.md) | read | Retrieves reviews from Shopper Approved. |
| [Update or Cancel Review](actions/update-or-cancel-review.md) | update | Updates or cancels a review in Shopper Approved. |

### Review Aggregate

| Action | Operation | Description |
| --- | --- | --- |
| [Get Review Aggregate Statistics](actions/get-review-aggregate-statistics.md) | read | Retrieves review aggregate statistics from Shopper Approved. |

