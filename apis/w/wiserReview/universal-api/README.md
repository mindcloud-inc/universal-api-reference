# <img src="https://images.mindcloud.co/apps/icons/icon-256x256_1774895568614.png" alt="WiserReview logo" width="28" height="28"> WiserReview: Universal API

Collect, manage, and display product reviews

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/wiserReview/latest
- **Category:** Commerce
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://wiserreview.com
- **Vendor API docs:** https://apidocs.wiserreview.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Reviews](actions/list-reviews.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wiserReview/actions/list-reviews/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (6)

### Auth Token

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Token](actions/generate-token.md) | read | Generates an auth token for WiserReview. |

### Product Rating

| Action | Operation | Description |
| --- | --- | --- |
| [Get Star Ratings](actions/get-star-ratings.md) | read | Retrieves star ratings for a product from WiserReview. |

### Review

| Action | Operation | Description |
| --- | --- | --- |
| [Create Review](actions/create-review.md) | create | Creates a new review in WiserReview. |
| [Get Product Review Data](actions/get-product-review-data.md) | read | Retrieves product review data from WiserReview. |
| [List Reviews](actions/list-reviews.md) | read | Retrieves reviews from WiserReview. |
| [List Reviews By Product](actions/list-reviews-by-product.md) | read | Retrieves reviews for a product from WiserReview. |

