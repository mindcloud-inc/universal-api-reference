# <img src="https://images.mindcloud.co/apps/icons/turis_1774648647673.png" alt="Turis logo" width="28" height="28"> Turis: Universal API

Manage wholesale orders, products, buyers, and companies in Turis

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/turis/latest
- **Category:** Commerce
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://turis.app
- **Vendor API docs:** https://documenter.getpostman.com/view/16452985/TzkyP1Er

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Orders](actions/list-orders.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/turis/actions/list-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Buyer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Buyer](actions/create-buyer.md) | create | Creates a new buyer in Turis. |
| [Get Buyer](actions/get-buyer.md) | read | Retrieves a buyer from Turis. |
| [List Buyers](actions/list-buyers.md) | read | Retrieves buyers from Turis. |
| [Update Buyer](actions/update-buyer.md) | update | Updates an existing buyer in Turis. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/create-category.md) | create | Creates a new category in Turis. |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from Turis. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a new company in Turis. |
| [Get Company](actions/get-company.md) | read | Retrieves a company from Turis. |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from Turis. |
| [Update Company](actions/update-company.md) | update | Updates an existing company in Turis. |

### Currency

| Action | Operation | Description |
| --- | --- | --- |
| [List Currencies](actions/list-currencies.md) | read | Retrieves currencies from Turis. |

### Delivery

| Action | Operation | Description |
| --- | --- | --- |
| [Create Delivery](actions/create-delivery.md) | create | Creates a new delivery in Turis. |
| [List Deliveries](actions/list-deliveries.md) | read | Retrieves deliveries from Turis. |
| [Update Delivery](actions/update-delivery.md) | update | Updates an existing delivery in Turis. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Add Products to Order](actions/add-products-to-order.md) | update | Adds products to a Turis order. |
| [Create Order](actions/create-order.md) | create | Creates a new order in Turis. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Turis. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Turis. |
| [List Orders by Status](actions/list-orders-by-status.md) | read | Retrieves orders in Turis by status. |
| [List Orders Updated Between Dates](actions/list-orders-updated-between-dates.md) | read | Retrieves Turis orders updated between two dates. |
| [Update Order](actions/update-order.md) | update | Updates an existing order in Turis. |
| [Update Order Items](actions/update-order-items.md) | update | Updates items in a Turis order. |
| [Update Order Tags](actions/update-order-tags.md) | update | Updates tags on a Turis order. |

### Order Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Statuses](actions/list-order-statuses.md) | read | Retrieves order statuses from Turis. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Turis. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Turis. |
| [List Products](actions/list-products.md) | read | Retrieves products from Turis. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Turis. |
| [Update Product Inventory](actions/update-product-inventory.md) | update | Updates product inventory in Turis. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tags](actions/create-tags.md) | create | Creates one or more tags in Turis. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from Turis. |

