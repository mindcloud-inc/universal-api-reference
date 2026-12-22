# <img src="https://images.mindcloud.co/apps/icons/goldbelly_1778006461646.png" alt="Goldbelly logo" width="28" height="28"> Goldbelly: Universal API

Goldbelly 3PL API wrapper for orders, tracking, product inventory, subproduct inventory, and gift cards.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/goldbelly/latest
- **Category:** Commerce
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.goldbelly.com
- **Vendor API docs:** https://drive.google.com/file/d/1vH97uUnbEu3v2rs8JrZRi4oNAdp_uqWd/view?usp=sharing

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Products](actions/list-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goldbelly/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Gift Card

| Action | Operation | Description |
| --- | --- | --- |
| [Create Gift Card](actions/create-gift-card.md) | create |  |
| [Debit Gift Card](actions/debit-gift-card.md) | update |  |
| [Get Gift Card](actions/get-gift-card.md) | read |  |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update Orders](actions/bulk-update-orders.md) | update |  |
| [List Orders](actions/list-orders.md) | read |  |

### Product Variants

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update Subproducts](actions/bulk-update-subproducts.md) | update |  |
| [List Subproducts](actions/list-subproducts.md) | read |  |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Update Products](actions/bulk-update-products.md) | update |  |
| [List Products](actions/list-products.md) | read |  |

### Tracking

| Action | Operation | Description |
| --- | --- | --- |
| [Get Tracking](actions/get-tracking.md) | read |  |

