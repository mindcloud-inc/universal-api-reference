# <img src="https://images.mindcloud.co/apps/icons/sellty_1776867196487.png" alt="Sellty logo" width="28" height="28"> Sellty: Universal API

Manage Sellty products, orders, categories, and groups

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sellty/latest
- **Category:** Commerce
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://sellty.ru
- **Vendor API docs:** https://my.sellty.ru/seller/api/documentation/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Categories](actions/list-categories.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sellty/actions/list-categories/run" \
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

### Access Token

| Action | Operation | Description |
| --- | --- | --- |
| [Authenticate](actions/authenticate.md) | read |  |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read |  |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Groups](actions/list-groups.md) | read |  |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order](actions/get-order.md) | read |  |
| [List Orders](actions/list-orders.md) | read |  |
| [List Orders By Email](actions/list-orders-by-email.md) | read |  |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create |  |
| [Delete Product](actions/delete-product.md) | delete |  |
| [List Products](actions/list-products.md) | read |  |
| [Update Product](actions/update-product.md) | update |  |

