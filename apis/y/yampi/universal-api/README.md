# <img src="https://images.mindcloud.co/apps/icons/yampi_1776713070576.png" alt="Yampi logo" width="28" height="28"> Yampi: Universal API

Yampi app built on the official REST API using direct API credentials (Alias, User Token, and User Secret Key).

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/yampi/latest
- **Category:** Commerce
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.yampi.com.br/
- **Vendor API docs:** https://docs.yampi.com.br/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Authenticated User](actions/get-authenticated-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yampi/actions/get-authenticated-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Addresses

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Address](actions/get-customer-address.md) | read | Retrieves the specified customer address from Yampi. |
| [List Customer Addresses](actions/list-customer-addresses.md) | read | Retrieves the addresses for a customer in Yampi. |
| [List Order Addresses](actions/list-order-addresses.md) | read | Retrieves the addresses for an order in Yampi. |

### Brand

| Action | Operation | Description |
| --- | --- | --- |
| [Get Brand](actions/get-brand.md) | read | Retrieves the specified brand from Yampi. |
| [List Brands](actions/list-brands.md) | read | Retrieves a list of brands from Yampi. |

### Carts

| Action | Operation | Description |
| --- | --- | --- |
| [List Customer Carts](actions/list-customer-carts.md) | read | Retrieves abandoned carts for a customer in Yampi. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Get Category](actions/get-category.md) | read | Retrieves the specified category from Yampi. |
| [List Categories](actions/list-categories.md) | read | Retrieves a list of categories from Yampi. |

### Checkouts

| Action | Operation | Description |
| --- | --- | --- |
| [List Checkout Config](actions/list-checkout-config.md) | read | Retrieves the checkout configuration from Yampi. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [List Customizations](actions/list-customizations.md) | read | Retrieves a list of customizations from Yampi. |

### Customer Filter

| Action | Operation | Description |
| --- | --- | --- |
| [List Customer Filters](actions/list-customer-filters.md) | read | Retrieves customer search filters from Yampi. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read | Retrieves the specified customer from Yampi. |
| [List Customers](actions/list-customers.md) | read | Retrieves a list of customers from Yampi. |

### Inventory Levels

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Stocks](actions/list-product-stocks.md) | read | Retrieves SKU stock levels for a product in Yampi. |

### Lead Filter

| Action | Operation | Description |
| --- | --- | --- |
| [List Lead Filters](actions/list-lead-filters.md) | read | Retrieves lead search filters from Yampi. |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [Get Lead](actions/get-lead.md) | read | Retrieves the specified lead from Yampi. |
| [List Leads](actions/list-leads.md) | read | Retrieves a list of leads from Yampi. |

### Order Filter

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Filters](actions/list-order-filters.md) | read | Retrieves order search filters from Yampi. |

### Order Lines

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Items](actions/list-order-items.md) | read | Retrieves the items for an order in Yampi. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order](actions/get-order.md) | read | Retrieves the specified order from Yampi. |
| [List Orders](actions/list-orders.md) | read | Retrieves a list of orders from Yampi. |

### Product Combo

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Combos](actions/list-product-combos.md) | read | Retrieves the combos for a product in Yampi. |

### Product Comment

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Comments](actions/list-product-comments.md) | read | Retrieves a list of product comments from Yampi. |

### Product Promotion

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Promotions](actions/list-product-promotions.md) | read | Retrieves the promotions for a product in Yampi. |

### Product Review

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Reviews](actions/list-product-reviews.md) | read | Retrieves the reviews for a product in Yampi. |

### Product Variants

| Action | Operation | Description |
| --- | --- | --- |
| [List Product SKUs](actions/list-product-skus.md) | read | Retrieves the SKUs for a product in Yampi. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read | Retrieves public product details from Yampi by slug. |
| [List Category Products](actions/list-category-products.md) | read | Retrieves products assigned to a category in Yampi. |
| [List Products](actions/list-products.md) | read | Retrieves a list of products from Yampi. |

### Shipments

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Tracking](actions/list-order-tracking.md) | read | Retrieves tracking details for an order in Yampi. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authenticated User](actions/get-authenticated-user.md) | read | Retrieves the authenticated user from Yampi. |

