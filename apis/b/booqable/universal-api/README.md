# <img src="https://images.mindcloud.co/apps/icons/booqable_1773271901625.png" alt="Booqable logo" width="28" height="28"> Booqable: Universal API

Manage rental inventory, orders, customers, and payments

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/booqable/latest
- **Category:** Commerce
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://booqable.com
- **Vendor API docs:** https://developers.booqable.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Items](actions/list-items.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/booqable/actions/list-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (23)

### Availability

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Availability](actions/get-product-availability.md) | read | Retrieves availability for a product in Booqable. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in Booqable. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Booqable. |
| [List Customers](actions/list-customers.md) | read | Retrieves customer records from Booqable. |
| [Search Customers](actions/search-customers.md) | read | Finds customers in Booqable by search criteria. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in Booqable. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Item](actions/get-item.md) | read | Retrieves an item from Booqable. |
| [List Items](actions/list-items.md) | read | Retrieves item records from Booqable. |
| [Search Items](actions/search-items.md) | read | Finds items in Booqable by search criteria. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates a new order in Booqable. |
| [Get New Order](actions/get-new-order.md) | read | Retrieves an existing or new order for the current employee in Booqable. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Booqable. |
| [List Orders](actions/list-orders.md) | read | Retrieves order records from Booqable. |
| [Search Orders](actions/search-orders.md) | read | Finds orders in Booqable by search criteria. |
| [Update Order](actions/update-order.md) | update | Updates an existing order in Booqable. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Booqable. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Booqable. |
| [List Products](actions/list-products.md) | read | Retrieves product records from Booqable. |
| [Search Products](actions/search-products.md) | read | Finds products in Booqable by search criteria. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Booqable. |

### Stock Item

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stock Item](actions/get-stock-item.md) | read | Retrieves a stock item from Booqable. |
| [List Stock Items](actions/list-stock-items.md) | read | Retrieves stock item records from Booqable. |
| [Update Stock Item](actions/update-stock-item.md) | update | Updates an existing stock item in Booqable. |

