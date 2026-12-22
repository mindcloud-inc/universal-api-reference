# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-04-21-as-17_1776801957991.png" alt="ShopWired logo" width="28" height="28"> ShopWired: Universal API

Build e-commerce automations for ShopWired stores, including products, orders, customers, catalog data, stock, and store metadata.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/shopWired/latest
- **Category:** Commerce
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://shopwired.co.uk
- **Vendor API docs:** https://shopwired.readme.io

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Retrieve business details](actions/get-business.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shopWired/actions/get-business/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Get a specific category](actions/get-category-by-id.md) | read | Retrieves a category from ShopWired by ID. |
| [Get total category count](actions/get-category-count.md) | read | Retrieves the total category count from ShopWired. |
| [List categories](actions/list-categories.md) | read | Retrieves categories from ShopWired. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve business details](actions/get-business.md) | read | Retrieves business details from ShopWired. |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [List product customisation fields](actions/list-product-customization-fields.md) | read | Retrieves customisation fields for a product from ShopWired. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Get a specific customer](actions/get-customer-by-id.md) | read | Retrieves a customer from ShopWired by ID. |
| [Get total customer count](actions/get-customer-count.md) | read | Retrieves the total customer count from ShopWired. |
| [List customers](actions/list-customers.md) | read | Retrieves customers from ShopWired. |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [List product images](actions/list-product-images.md) | read | Retrieves images for a product from ShopWired. |

### Inventory Levels

| Action | Operation | Description |
| --- | --- | --- |
| [Retrieve stock quantity](actions/get-stock.md) | read | Retrieves stock quantities from ShopWired by SKU. |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Get a specific country](actions/get-country-by-id.md) | read | Retrieves a country from ShopWired by ID. |
| [List countries](actions/list-countries.md) | read | Retrieves countries from ShopWired. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get an incomplete order by ID](actions/get-incomplete-order.md) | read | Retrieves an incomplete order from ShopWired by ID. |
| [Get total incomplete order count](actions/get-incomplete-order-count.md) | read | Retrieves the total incomplete order count from ShopWired. |
| [Get an order by ID](actions/get-order.md) | read | Retrieves an order from ShopWired by ID. |
| [Get order count](actions/get-order-count.md) | read | Retrieves the total order count from ShopWired. |
| [List incomplete orders](actions/list-incomplete-orders.md) | read | Retrieves incomplete orders from ShopWired. |
| [List orders](actions/list-orders.md) | read | Retrieves orders from ShopWired. |
| [Search for orders](actions/search-orders.md) | read | Finds orders in ShopWired by keyword. |

### Payment Methods

| Action | Operation | Description |
| --- | --- | --- |
| [List external payment methods](actions/list-payment-methods.md) | read | Retrieves external payment methods from ShopWired. |

### Product Variants

| Action | Operation | Description |
| --- | --- | --- |
| [Get a specific product variation](actions/get-product-variation-by-id.md) | read | Retrieves a product variation from ShopWired by ID. |
| [List product variations](actions/list-product-variations.md) | read | Retrieves variations for a product from ShopWired. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get a single product](actions/get-product-by-id.md) | read | Retrieves a product from ShopWired by ID. |
| [List products](actions/list-products.md) | read | Retrieves products from ShopWired. |
| [Search products](actions/search-products.md) | read | Finds products in ShopWired by keyword. |

### Satisfaction Responses

| Action | Operation | Description |
| --- | --- | --- |
| [List product reviews](actions/list-product-reviews.md) | read | Retrieves reviews for a product from ShopWired. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [List order statuses](actions/list-order-statuses.md) | read | Retrieves order statuses from ShopWired. |

### Subscribers

| Action | Operation | Description |
| --- | --- | --- |
| [Get a specific newsletter subscriber](actions/get-newsletter-subscriber.md) | read | Retrieves a newsletter subscriber from ShopWired by ID. |
| [List newsletter subscribers](actions/list-newsletter-subscribers.md) | read | Retrieves newsletter subscribers from ShopWired. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get a specific brand](actions/get-brand-by-id.md) | read | Retrieves a brand from ShopWired by ID. |
| [Get total brand count](actions/get-brand-count.md) | read | Retrieves the total brand count from ShopWired. |
| [Get total filter group count](actions/get-filter-group-count.md) | read | Retrieves the total filter group count from ShopWired. |
| [Get a product choice](actions/get-product-choice.md) | read | Retrieves a product choice from ShopWired by ID. |
| [Get a product option](actions/get-product-option-by-id.md) | read | Retrieves a product option from ShopWired by ID. |
| [List active brands](actions/list-brands.md) | read | Retrieves active brands from ShopWired. |
| [List business features](actions/list-business-features.md) | read | Retrieves enabled business features from ShopWired. |
| [List filter groups](actions/list-filter-groups.md) | read | Retrieves filter groups from ShopWired. |
| [List product choices](actions/list-product-choices.md) | read | Retrieves choices for a product from ShopWired. |
| [List product extras](actions/list-product-extras.md) | read | Retrieves extras for a product from ShopWired. |
| [List product options](actions/list-product-options.md) | read | Retrieves options for a product from ShopWired. |

