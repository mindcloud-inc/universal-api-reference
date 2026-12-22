# <img src="https://images.mindcloud.co/apps/icons/keysender-icon-square_1775674815946.png" alt="Keysender logo" width="28" height="28"> Keysender: Universal API

Keysender is a digital product fulfillment platform API for catalog browsing, order reservation, order creation, customer management, and code/database operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/keysender/latest
- **Category:** Commerce
- **Actions:** 39
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.keysender.com
- **Vendor API docs:** https://panel.keysender.co.uk/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Products](actions/list-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/keysender/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (39)

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a customer in Keysender. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes an existing customer from Keysender. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Keysender. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in Keysender. |

### Databases

| Action | Operation | Description |
| --- | --- | --- |
| [Create Database](actions/create-database.md) | create | Creates a database in Keysender. |
| [Delete Database](actions/delete-database.md) | delete | Deletes an existing database from Keysender. |
| [Get Database](actions/get-database.md) | read | Retrieves a database from Keysender. |
| [Get Databases](actions/get-databases.md) | read | Retrieves databases from Keysender. |
| [Update Database](actions/update-database.md) | update | Updates an existing database in Keysender. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Code](actions/delete-code.md) | delete | Deletes an existing code from Keysender. |
| [Get Codes](actions/get-codes.md) | read | Retrieves codes from Keysender. |
| [Update Code](actions/update-code.md) | update | Updates an existing code in Keysender. |
| [Upload Text Codes](actions/upload-text-codes.md) | create | Uploads text codes to Keysender. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Order Item](actions/cancel-order-item.md) | update | Cancels an order item in Keysender. |
| [Create Order From Reservation](actions/create-order-from-reservation.md) | create | Creates an order from a Keysender reservation. |
| [Get Order Details](actions/get-order-details.md) | read | Retrieves order details from Keysender. |
| [Reserve Catalog Items](actions/reserve-catalog-items.md) | create | Creates a catalog reservation in Keysender. |
| [Top Up Order Item](actions/top-up-order-item.md) | create | Creates a top-up for a Keysender order item. |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Add Custom Transaction](actions/add-custom-transaction.md) | create | Creates a custom transaction in Keysender. |
| [Add Transaction From Source](actions/add-transaction-from-source.md) | create | Creates a transaction from a source in Keysender. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product By SKU](actions/get-product-by-sku.md) | read | Retrieves a product from Keysender by SKU. |
| [List Discounted Products](actions/list-discounted-products.md) | read | Retrieves discounted products from Keysender. |
| [List Products](actions/list-products.md) | read | Retrieves products from Keysender. |
| [List Products By Category](actions/list-products-by-category.md) | read | Retrieves products from Keysender in a category. |
| [List Products By Category And Region](actions/list-products-by-category-and-region.md) | read | Retrieves products from Keysender for a category and region. |
| [List Products By Language](actions/list-products-by-language.md) | read | Retrieves products from Keysender for a language. |
| [List Products By Maximum Price](actions/list-products-by-maximum-price.md) | read | Retrieves products from Keysender below a maximum price. |
| [List Products By Minimum Price](actions/list-products-by-minimum-price.md) | read | Retrieves products from Keysender above a minimum price. |
| [List Products By Minimum Quantity](actions/list-products-by-minimum-quantity.md) | read | Retrieves products from Keysender above a minimum quantity. |
| [List Products By Price Range](actions/list-products-by-price-range.md) | read | Retrieves products from Keysender within a price range. |
| [List Products By Region](actions/list-products-by-region.md) | read | Retrieves products from Keysender for a region. |
| [List Products By Region And Language](actions/list-products-by-region-and-language.md) | read | Retrieves products from Keysender for a region and language. |
| [List Products By Type](actions/list-products-by-type.md) | read | Retrieves products from Keysender by type. |
| [List Products For Bulk Fulfillment](actions/list-products-for-bulk-fulfillment.md) | read | Retrieves products from Keysender for bulk fulfillment. |
| [List Products Sorted By Price Descending](actions/list-products-sorted-by-price-descending.md) | read | Retrieves products from Keysender sorted by descending price. |
| [List Products Updated Since](actions/list-products-updated-since.md) | read | Retrieves products updated since a date from Keysender. |
| [List Products With Additional Information](actions/list-products-with-additional-information.md) | read | Retrieves products with additional information from Keysender. |
| [Search Products By Name](actions/search-products-by-name.md) | read | Finds products in Keysender by name. |
| [Search Products By SKU](actions/search-products-by-sku.md) | read | Finds products in Keysender by SKU. |

