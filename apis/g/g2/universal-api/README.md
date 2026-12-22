# <img src="https://images.mindcloud.co/apps/icons/g2_1782742991833.png" alt="G2 logo" width="28" height="28"> G2: Universal API

Access buyer intent, reviews, products, and categories from G2

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/g2/latest
- **Category:** Marketing
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.g2.com
- **Vendor API docs:** https://data.g2.com/api/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Categories](actions/list-categories.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/g2/actions/list-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (10)

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Get Category](actions/get-category.md) | read | Retrieves a category from G2. |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from G2. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read | Retrieves a product from G2. |
| [List Products](actions/list-products.md) | read | Retrieves products from G2. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Browse Product Buyer Intent](actions/browse-product-buyer-intent.md) | read | Retrieves buyer intent interactions for a product in G2. |
| [Retrieve Market Signals](actions/retrieve-market-signals.md) | read | Retrieves category buyer intent signals from G2 for a date range. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Question](actions/get-question.md) | read | Retrieves a question from G2. |
| [List Questions](actions/list-questions.md) | read | Retrieves questions from G2. |

### Vendors

| Action | Operation | Description |
| --- | --- | --- |
| [Get Vendor](actions/get-vendor.md) | read | Retrieves a vendor from G2. |
| [List Vendors](actions/list-vendors.md) | read | Retrieves vendors from G2. |

