# <img src="https://images.mindcloud.co/apps/icons/id-x-d-yy-lzn-logos_1774640821892.jpeg" alt="Reloadify logo" width="28" height="28"> Reloadify: Universal API

Reloadify is a retention marketing platform for ecommerce that helps merchants sync customer, product, order, cart, and review data to power email automation and personalization.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/reloadify/latest
- **Category:** Marketing
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.reloadify.com/en
- **Vendor API docs:** https://app.reloadify.com/api-docs/index.html

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Languages](actions/list-languages.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reloadify/actions/list-languages/run" \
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

### Brand

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Brand](actions/create-or-update-brand.md) | update | Creates or updates a brand in Reloadify. |
| [Get Brand](actions/get-brand.md) | read | Retrieves a brand from Reloadify. |
| [List Brands](actions/list-brands.md) | read | Retrieves brands from Reloadify. |

### Cart

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Shopping Cart](actions/create-or-update-shopping-cart.md) | update | Creates or updates a shopping cart in Reloadify. |
| [Get Shopping Cart](actions/get-shopping-cart.md) | read | Retrieves a shopping cart from Reloadify. |
| [List Shopping Carts](actions/list-shopping-carts.md) | read | Retrieves shopping carts from Reloadify. |

### Cart Product

| Action | Operation | Description |
| --- | --- | --- |
| [Add Product To Cart](actions/add-product-to-cart.md) | update | Adds a product to a shopping cart in Reloadify. |
| [List Cart Products](actions/list-cart-products.md) | read | Retrieves products for a shopping cart in Reloadify. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Category](actions/create-or-update-category.md) | update | Creates or updates a category in Reloadify. |
| [Get Category](actions/get-category.md) | read | Retrieves a category from Reloadify. |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from Reloadify. |
| [List Product Categories](actions/list-product-categories.md) | read | Retrieves product categories from Reloadify. |

### Category Product

| Action | Operation | Description |
| --- | --- | --- |
| [Add Product To Category](actions/add-product-to-category.md) | update | Adds a product to a category in Reloadify. |

### Custom Attribute

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Custom Attribute](actions/create-or-update-custom-attribute.md) | update | Creates or updates a custom attribute in Reloadify. |
| [List Custom Attributes](actions/list-custom-attributes.md) | read | Retrieves custom attributes from Reloadify. |

### Global Unsubscription

| Action | Operation | Description |
| --- | --- | --- |
| [Create Global Unsubscription](actions/create-global-unsubscription.md) | create | Creates a global unsubscription in Reloadify. |
| [List Global Unsubscribes](actions/list-global-unsubscribes.md) | read | Retrieves global unsubscribes from Reloadify. |

### Language

| Action | Operation | Description |
| --- | --- | --- |
| [List Languages](actions/list-languages.md) | read | Retrieves languages from Reloadify. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Order](actions/create-or-update-order.md) | update | Creates or updates an order in Reloadify. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Reloadify. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Reloadify. |

### Order Line

| Action | Operation | Description |
| --- | --- | --- |
| [Add Product To Order](actions/add-product-to-order.md) | update | Adds a product to an order in Reloadify. |
| [List Order Products](actions/list-order-products.md) | read | Retrieves products for an order in Reloadify. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Product](actions/create-or-update-product.md) | update | Creates or updates a product in Reloadify. |
| [List Brand Products](actions/list-brand-products.md) | read | Retrieves products for a brand in Reloadify. |

### Product Variants

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Variant](actions/create-or-update-variant.md) | update | Creates or updates a product variant in Reloadify. |
| [Get Variant](actions/get-variant.md) | read | Retrieves a product variant from Reloadify. |
| [List Product Variants](actions/list-product-variants.md) | read | Retrieves product variants from Reloadify. |
| [List Variants](actions/list-variants.md) | read | Retrieves product variants from Reloadify. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Reloadify. |
| [List Category Products](actions/list-category-products.md) | read | Retrieves category products from Reloadify. |
| [List Products](actions/list-products.md) | read | Retrieves products from Reloadify. |
| [List Relevant Products](actions/list-relevant-products.md) | read | Retrieves relevant products from Reloadify. |

### Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Profile](actions/create-or-update-profile.md) | update | Creates or updates a profile in Reloadify by email. |
| [Get Profile](actions/get-profile.md) | read | Retrieves a profile from Reloadify. |
| [List Profiles](actions/list-profiles.md) | read | Retrieves profiles from Reloadify. |

### Purchase Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Purchase Event](actions/create-purchase-event.md) | create | Creates a server-side purchase event in Reloadify. |

### Review

| Action | Operation | Description |
| --- | --- | --- |
| [Create Or Update Review](actions/create-or-update-review.md) | update | Creates or updates a review in Reloadify. |
| [Get Review](actions/get-review.md) | read | Retrieves a review from Reloadify. |
| [List Reviews](actions/list-reviews.md) | read | Retrieves reviews from Reloadify. |

