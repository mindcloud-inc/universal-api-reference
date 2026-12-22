# <img src="https://images.mindcloud.co/apps/icons/advant-shop_1776461106480.png" alt="AdvantShop logo" width="28" height="28"> AdvantShop: Universal API

AdvantShop store API wrapper for orders, customers, catalog, products, categories, leads, bonus cards, and storefront data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/advantShop/latest
- **Category:** Commerce
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.advantshop.net
- **Vendor API docs:** https://www.advantshop.net/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Initialize Store](actions/initialize-store.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/advantShop/actions/initialize-store/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Catalogs

| Action | Operation | Description |
| --- | --- | --- |
| [Get Catalog](actions/get-catalog.md) | read | Retrieves the catalog from AdvantShop. |
| [Get Catalog Filter](actions/get-catalog-filter.md) | read | Retrieves catalog filters from AdvantShop. |
| [Get Full Catalog](actions/get-full-catalog.md) | read | Retrieves the full catalog from AdvantShop. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/create-category.md) | create | Creates a new category in AdvantShop. |
| [Get Category](actions/get-category.md) | read | Retrieves a category from AdvantShop. |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from AdvantShop. |
| [Update Category](actions/update-category.md) | update | Updates an existing category in AdvantShop. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Reviews](actions/list-product-reviews.md) | read | Retrieves product reviews from AdvantShop. |

### Creative Assets

| Action | Operation | Description |
| --- | --- | --- |
| [List Carousels](actions/list-carousels.md) | read | Retrieves carousel slides from AdvantShop. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in AdvantShop. |
| [Get Bonus Card](actions/get-bonus-card.md) | read | Retrieves a bonus card from AdvantShop. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from AdvantShop. |
| [Get Customer Bonuses](actions/get-customer-bonuses.md) | read | Retrieves a customer's bonus card from AdvantShop. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from AdvantShop. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in AdvantShop. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [List Customer Groups](actions/list-customer-groups.md) | read | Retrieves customer groups from AdvantShop. |

### Inventory Levels

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Stocks](actions/list-product-stocks.md) | read | Retrieves product stock levels from AdvantShop. |

### Leads

| Action | Operation | Description |
| --- | --- | --- |
| [Create Lead](actions/create-lead.md) | create | Creates a new lead in AdvantShop. |
| [List Leads](actions/list-leads.md) | read | Retrieves leads from AdvantShop. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Change Order Status](actions/change-order-status.md) | update | Updates an order status in AdvantShop. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from AdvantShop. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from AdvantShop. |
| [Set Order Paid](actions/set-order-paid.md) | update | Marks an order as paid in AdvantShop. |

### Prices

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Product Price](actions/calculate-product-price.md) | read | Calculates a product price in AdvantShop. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Autocomplete Search](actions/autocomplete-search.md) | read | Finds product and category matches in AdvantShop. |
| [Count Catalog Filter Products](actions/count-catalog-filter-products.md) | read | Retrieves the product count for a catalog filter in AdvantShop. |
| [Count Search Filter Products](actions/count-search-filter-products.md) | read | Retrieves the product count for a search filter in AdvantShop. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from AdvantShop. |
| [Get Product Properties](actions/get-product-properties.md) | read | Retrieves product properties from AdvantShop. |
| [Get Search Filter](actions/get-search-filter.md) | read | Retrieves search filters from AdvantShop. |
| [List Product Gifts](actions/list-product-gifts.md) | read | Retrieves product gifts from AdvantShop. |
| [List Related Products](actions/list-related-products.md) | read | Retrieves related products from AdvantShop. |
| [Search Catalog](actions/search-catalog.md) | read | Finds product and category matches in AdvantShop. |

### Statuses

| Action | Operation | Description |
| --- | --- | --- |
| [List Order Statuses](actions/list-order-statuses.md) | read | Retrieves order statuses from AdvantShop. |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [List Bonus Card Transactions](actions/list-bonus-card-transactions.md) | read | Retrieves bonus card transactions from AdvantShop. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bonus Card Settings](actions/get-bonus-card-settings.md) | read | Retrieves bonus card settings from AdvantShop. |
| [Get Settings](actions/get-settings.md) | read | Retrieves settings from AdvantShop. |
| [Initialize Store](actions/initialize-store.md) | read | Retrieves store initialization data from AdvantShop. |
| [List Bonus Grades](actions/list-bonus-grades.md) | read | Retrieves bonus grades from AdvantShop. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Managers](actions/list-managers.md) | read | Retrieves managers from AdvantShop. |

