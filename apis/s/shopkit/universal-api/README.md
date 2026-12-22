# <img src="https://images.mindcloud.co/apps/icons/shopkit_1774629778632.png" alt="Shopkit logo" width="28" height="28"> Shopkit: Universal API

Manage store data, products, categories, brands, orders, clients, coupons, media, webhooks, and stats in Shopkit.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/shopkit/latest
- **Category:** Commerce
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://shopk.it/
- **Vendor API docs:** https://shopk.it/developers/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Store](actions/get-store.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shopkit/actions/get-store/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Brand

| Action | Operation | Description |
| --- | --- | --- |
| [Create Brand](actions/create-brand.md) | create | Creates a new brand in Shopkit. |
| [Delete Brand](actions/delete-brand.md) | delete | Deletes an existing brand from Shopkit. |
| [List Brands](actions/list-brands.md) | read | Retrieves brands from Shopkit. |
| [Update Brand](actions/update-brand.md) | update | Updates an existing brand in Shopkit. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/create-category.md) | create | Creates a new category in Shopkit. |
| [Delete Category](actions/delete-category.md) | delete | Deletes an existing category from Shopkit. |
| [List Categories](actions/list-categories.md) | read | Retrieves categories from Shopkit. |
| [Update Category](actions/update-category.md) | update | Updates an existing category in Shopkit. |

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a new client in Shopkit. |
| [Delete Client](actions/delete-client.md) | delete | Deletes an existing client from Shopkit. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from Shopkit. |
| [Update Client](actions/update-client.md) | update | Updates an existing client in Shopkit. |

### Coupon

| Action | Operation | Description |
| --- | --- | --- |
| [Create Coupon](actions/create-coupon.md) | create | Creates a new coupon in Shopkit. |
| [Delete Coupon](actions/delete-coupon.md) | delete | Deletes an existing coupon from Shopkit. |
| [List Coupons](actions/list-coupons.md) | read | Retrieves coupons from Shopkit. |
| [Update Coupon](actions/update-coupon.md) | update | Updates an existing coupon in Shopkit. |

### Media

| Action | Operation | Description |
| --- | --- | --- |
| [List Media](actions/list-media.md) | read | Retrieves media from Shopkit. |
| [Upload Media](actions/upload-media.md) | create | Uploads media to Shopkit. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Order](actions/delete-order.md) | delete | Deletes an existing order from Shopkit. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from Shopkit. |
| [Update Order](actions/update-order.md) | update | Updates an existing order in Shopkit. |
| [Update Orders in Bulk](actions/update-orders-in-bulk.md) | update | Updates existing orders in bulk in Shopkit. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Shopkit. |
| [Delete Product](actions/delete-product.md) | delete | Deletes an existing product from Shopkit. |
| [List Products](actions/list-products.md) | read | Retrieves products from Shopkit. |
| [Search Products](actions/search-products.md) | read | Finds products in Shopkit by search query. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Shopkit. |

### Product Option

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Product Option](actions/delete-product-option.md) | delete | Deletes an existing product option from Shopkit. |
| [List Product Options](actions/list-product-options.md) | read | Retrieves product options from Shopkit. |
| [Update Product Option](actions/update-product-option.md) | update | Updates an existing product option in Shopkit. |

### Product Option Group

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product Option Group](actions/create-product-option-group.md) | create | Creates a new product option group in Shopkit. |
| [Delete Product Option Group](actions/delete-product-option-group.md) | delete | Deletes an existing product option group from Shopkit. |
| [List Product Option Groups](actions/list-product-option-groups.md) | read | Retrieves product option groups from Shopkit. |
| [Update Product Option Group](actions/update-product-option-group.md) | update | Updates an existing product option group in Shopkit. |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [List Shipments](actions/list-shipments.md) | read | Retrieves shipments from Shopkit. |

### Stats

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stats](actions/get-stats.md) | read | Retrieves store statistics from Shopkit. |

### Store

| Action | Operation | Description |
| --- | --- | --- |
| [Get Store](actions/get-store.md) | read | Retrieves store details from Shopkit. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Shopkit. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Shopkit. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Shopkit. |

