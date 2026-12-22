# <img src="https://images.mindcloud.co/apps/icons/voog-logo-square-black-text_1774977634312.png" alt="Voog logo" width="28" height="28"> Voog: Universal API

Manage Voog sites, content, assets, webhooks, users, and ecommerce resources through the Voog Site API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/voog/latest
- **Category:** Website & App Building / CMS
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.voog.com
- **Vendor API docs:** https://www.voog.com/developers/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List My Sites](actions/list-my-sites.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voog/actions/list-my-sites/run" \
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

### Article

| Action | Operation | Description |
| --- | --- | --- |
| [Create Article](actions/create-article.md) | create | Creates a new article in the current Voog site. |
| [Delete Article](actions/delete-article.md) | delete | Deletes an existing article from the current Voog site. |
| [Get Article](actions/get-article.md) | read | Retrieves an article from the current Voog site. |
| [List Articles](actions/list-articles.md) | read | Retrieves articles for the current Voog site. |
| [Update Article](actions/update-article.md) | update | Updates an existing article in the current Voog site. |

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Confirm Asset Upload](actions/confirm-asset-upload.md) | update | Confirms an asset upload in the current Voog site. |
| [Create Asset](actions/create-asset.md) | create | Creates a new asset in the current Voog site. |
| [Delete Asset](actions/delete-asset.md) | delete | Deletes an existing asset from the current Voog site. |
| [Get Asset](actions/get-asset.md) | read | Retrieves an asset from the current Voog site. |
| [List Assets](actions/list-assets.md) | read | Retrieves assets for the current Voog site. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Create Category](actions/create-category.md) | create | Creates a new category in the current Voog store. |
| [Delete Category](actions/delete-category.md) | delete | Deletes an existing category from the current Voog store. |
| [Get Category](actions/get-category.md) | read | Retrieves a category from the current Voog store. |
| [List Categories](actions/list-categories.md) | read | Retrieves categories for the current Voog store. |
| [Update Category](actions/update-category.md) | update | Updates an existing category in the current Voog store. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order](actions/get-order.md) | read | Retrieves an order from the current Voog store. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders for the current Voog store. |
| [Update Order](actions/update-order.md) | update | Updates an existing order in the current Voog store. |

### Pages

| Action | Operation | Description |
| --- | --- | --- |
| [Create Page](actions/create-page.md) | create | Creates a new page in the current Voog site. |
| [Delete Page](actions/delete-page.md) | delete | Deletes an existing page from the current Voog site. |
| [Duplicate Page](actions/duplicate-page.md) | create | Duplicates a page with its content in Voog. |
| [Get Page](actions/get-page.md) | read | Retrieves a page from the current Voog site. |
| [List Pages](actions/list-pages.md) | read | Retrieves pages for the current Voog site. |
| [Update Page](actions/update-page.md) | update | Updates an existing page in the current Voog site. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in the current Voog store. |
| [Delete Product](actions/delete-product.md) | delete | Deletes an existing product from the current Voog store. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from the current Voog store. |
| [List Products](actions/list-products.md) | read | Retrieves products for the current Voog store. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in the current Voog store. |

### Shipping Method

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Shipping Method](actions/get-order-shipping-method.md) | read | Retrieves the shipping method for a Voog order. |

### Site

| Action | Operation | Description |
| --- | --- | --- |
| [List My Sites](actions/list-my-sites.md) | read | Retrieves all available sites from your Voog account. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create Site User](actions/create-site-user.md) | create | Creates a new site user for protected pages in Voog. |
| [Delete Site User](actions/delete-site-user.md) | delete | Deletes an existing site user from the current Voog site. |
| [Get Site User](actions/get-site-user.md) | read | Retrieves a site user from the current Voog site. |
| [List Site Users](actions/list-site-users.md) | read | Retrieves site users for the current Voog site. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in the current Voog site. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from the current Voog site. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from the current Voog site. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks for the current Voog site. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in the current Voog site. |

