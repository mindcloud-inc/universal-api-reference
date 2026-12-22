# <img src="https://images.mindcloud.co/apps/icons/omnisend_1774537145891.png" alt="Omnisend logo" width="28" height="28"> Omnisend: Universal API

Omnisend helps ecommerce teams manage email and SMS marketing, customer data sync, orders, carts, products, and custom events from one platform.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/omnisend/latest
- **Category:** Marketing
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.omnisend.com
- **Vendor API docs:** https://api-docs.omnisend.com/reference/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Contacts](actions/list-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/omnisend/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Create Batch](actions/create-batch.md) | create | Creates a batch request in Omnisend. |

### Carts

| Action | Operation | Description |
| --- | --- | --- |
| [Get Cart](actions/get-cart.md) | read | Retrieves a cart from Omnisend. |
| [List Carts](actions/list-carts.md) | read | Retrieves carts from Omnisend. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/create-category.md) | create | Creates a new product category in Omnisend. |
| [List Categories](actions/list-categories.md) | read | Retrieves product categories from Omnisend. |
| [Update Category](actions/update-category.md) | update | Updates an existing product category in Omnisend. |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a contact in Omnisend, or updates an existing one. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from Omnisend. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from Omnisend. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in Omnisend. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [List Custom Events](actions/list-custom-events.md) | read | Retrieves custom events from Omnisend. |
| [Trigger Custom Event](actions/trigger-custom-event.md) | create | Triggers a custom event in Omnisend. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Omnisend. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Omnisend. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Omnisend. |
| [Delete Product](actions/delete-product.md) | delete | Deletes an existing product from Omnisend. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Omnisend. |
| [List Products](actions/list-products.md) | read | Retrieves products from Omnisend. |
| [Replace Product](actions/replace-product.md) | update | Replaces an existing product in Omnisend. |

