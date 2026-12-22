# <img src="https://images.mindcloud.co/apps/icons/preview-emporix-commerce_1776090543946.png" alt="Emporix Commerce Engine logo" width="28" height="28"> Emporix Commerce Engine: Universal API

Emporix Commerce Engine provides REST APIs for managing commerce resources including products, catalogs, categories, carts, orders, prices, legal entities, and availability.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/emporixCommerceEngine/latest
- **Category:** Commerce
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.emporix.com
- **Vendor API docs:** https://developer.emporix.io/api-references/api-guides/api-guides-and-references

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Products](actions/list-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emporixCommerceEngine/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Carts

| Action | Operation | Description |
| --- | --- | --- |
| [Add Cart Item](actions/add-cart-item.md) | create | Adds an item to a cart in Emporix Commerce Engine. |
| [Create Cart](actions/create-cart.md) | create | Creates a new cart in Emporix Commerce Engine. |
| [Get Cart](actions/get-cart.md) | read | Retrieves a cart from Emporix Commerce Engine. |
| [List Cart Items](actions/list-cart-items.md) | read | Retrieves items in a cart from Emporix Commerce Engine. |
| [List Carts](actions/list-carts.md) | read | Retrieves carts from Emporix Commerce Engine. |
| [Search Carts](actions/search-carts.md) | read | Finds carts in Emporix Commerce Engine by search criteria. |
| [Validate Cart](actions/validate-cart.md) | read | Retrieves cart validation results from Emporix Commerce Engine. |

### Catalogs

| Action | Operation | Description |
| --- | --- | --- |
| [Create Catalog](actions/create-catalog.md) | create | Creates a new catalog in Emporix Commerce Engine. |
| [Get Catalog](actions/get-catalog.md) | read | Retrieves a catalog from Emporix Commerce Engine. |
| [List Catalogs](actions/list-catalogs.md) | read | Retrieves catalogs from Emporix Commerce Engine. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Get Category](actions/get-category.md) | read | Retrieves a category from Emporix Commerce Engine. |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from Emporix Commerce Engine. |
| [List Category Trees](actions/list-category-trees.md) | read | Retrieves category trees from Emporix Commerce Engine. |
| [Search Categories](actions/search-categories.md) | read | Finds categories in Emporix Commerce Engine by search criteria. |

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Legal Entity](actions/get-legal-entity.md) | read | Retrieves a legal entity from Emporix Commerce Engine. |
| [List Legal Entities](actions/list-legal-entities.md) | read | Retrieves legal entities from Emporix Commerce Engine. |
| [Search Legal Entities](actions/search-legal-entities.md) | read | Finds legal entities in Emporix Commerce Engine by search criteria. |

### Inventory Levels

| Action | Operation | Description |
| --- | --- | --- |
| [List Site Availability](actions/list-site-availability.md) | read | Retrieves site availability from Emporix Commerce Engine. |

### Labels

| Action | Operation | Description |
| --- | --- | --- |
| [Get Label](actions/get-label.md) | read | Retrieves a label from Emporix Commerce Engine. |
| [List Labels](actions/list-labels.md) | read | Retrieves labels from Emporix Commerce Engine. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sales Order](actions/get-sales-order.md) | read | Retrieves a sales order from Emporix Commerce Engine. |
| [List Order Transitions](actions/list-order-transitions.md) | read | Retrieves sales order transitions from Emporix Commerce Engine. |
| [List Sales Orders](actions/list-sales-orders.md) | read | Retrieves sales orders from Emporix Commerce Engine. |
| [Search Sales Orders](actions/search-sales-orders.md) | read | Finds sales orders in Emporix Commerce Engine by search criteria. |
| [Update Order Status](actions/update-order-status.md) | update | Updates a sales order status in Emporix Commerce Engine. |

### Prices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Price](actions/get-price.md) | read | Retrieves a price from Emporix Commerce Engine. |
| [Get Price List](actions/get-price-list.md) | read | Retrieves a price list from Emporix Commerce Engine. |
| [List Price Lists](actions/list-price-lists.md) | read | Retrieves price lists from Emporix Commerce Engine. |
| [List Prices](actions/list-prices.md) | read | Retrieves prices from Emporix Commerce Engine. |
| [Match Prices](actions/match-prices.md) | read | Finds matching prices in Emporix Commerce Engine. |
| [Search Prices](actions/search-prices.md) | read | Finds prices in Emporix Commerce Engine by search criteria. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Emporix Commerce Engine. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Emporix Commerce Engine. |
| [List Product Templates](actions/list-product-templates.md) | read | Retrieves product templates from Emporix Commerce Engine. |
| [List Products](actions/list-products.md) | read | Retrieves products from Emporix Commerce Engine. |
| [Patch Product](actions/patch-product.md) | update | Updates part of a product in Emporix Commerce Engine. |
| [Search Products](actions/search-products.md) | read | Finds products in Emporix Commerce Engine by search criteria. |
| [Upsert Product](actions/upsert-product.md) | update | Updates a product in Emporix Commerce Engine, or creates it if missing. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Brand](actions/get-brand.md) | read | Retrieves a brand from Emporix Commerce Engine. |
| [List Brands](actions/list-brands.md) | read | Retrieves brands from Emporix Commerce Engine. |

