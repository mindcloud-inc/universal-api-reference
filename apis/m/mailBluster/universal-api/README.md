# <img src="https://images.mindcloud.co/apps/icons/favicon-23_1776271207012.png" alt="MailBluster logo" width="28" height="28"> MailBluster: Universal API

Manage MailBluster email marketing resources including leads, custom fields, products, orders, and ecommerce activity through the MailBluster API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mailBluster/latest
- **Category:** Communication / Email Communications
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mailbluster.com
- **Vendor API docs:** https://app.mailbluster.com/api-doc

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Fields](actions/list-fields.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailBluster/actions/list-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Fields](actions/list-fields.md) | read | Retrieves all custom fields from MailBluster. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead](actions/create-lead.md) | create | Creates a new lead in MailBluster. |
| [Delete Lead](actions/delete-lead.md) | delete | Deletes an existing lead from MailBluster by lead hash. |
| [Get Lead](actions/get-lead.md) | read | Retrieves a lead from MailBluster by lead hash. |
| [Update Lead](actions/update-lead.md) | update | Updates an existing lead in MailBluster by lead hash. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates a new order in MailBluster. |
| [Delete Order](actions/delete-order.md) | delete | Deletes an existing order from MailBluster. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from MailBluster. |
| [List Orders](actions/list-orders.md) | read | Retrieves a page of orders from MailBluster. |
| [Update Order](actions/update-order.md) | update | Updates an existing order in MailBluster. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in MailBluster. |
| [Delete Product](actions/delete-product.md) | delete | Deletes an existing product from MailBluster. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from MailBluster. |
| [List Products](actions/list-products.md) | read | Retrieves a page of products from MailBluster. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in MailBluster. |

