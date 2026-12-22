# <img src="https://images.mindcloud.co/apps/icons/printify-icon_1776087406957.png" alt="Printify logo" width="28" height="28"> Printify: Universal API

Connect Printify personal access tokens to manage shops, catalog blueprints, products, orders, uploads, print providers, and webhooks through the Printify REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/printify/latest
- **Category:** Commerce
- **Actions:** 35
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://printify.com/
- **Vendor API docs:** https://developers.printify.com/API-Doc-RREdits.html/1000

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Shops](actions/list-shops.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/printify/actions/list-shops/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (35)

### Blueprint

| Action | Operation | Description |
| --- | --- | --- |
| [Get Blueprint](actions/get-blueprint.md) | read | Retrieves a blueprint from Printify. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Order](actions/cancel-order.md) | update | Cancels an unpaid order in Printify. |
| [Send Order To Production](actions/send-order-to-production.md) | update | Sends an order to production in Printify. |
| [Submit Express Order](actions/submit-express-order.md) | create | Submits a Printify Express order. |
| [Submit Order](actions/submit-order.md) | create | Submits an order to Printify. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a product in Printify. |
| [Delete Product](actions/delete-product.md) | delete | Deletes a product from Printify. |
| [Publish Product](actions/publish-product.md) | update | Publishes a product in Printify. |
| [Set Product Publish Failed](actions/set-product-publish-failed.md) | update | Marks a product publish as failed in Printify. |
| [Set Product Publish Succeeded](actions/set-product-publish-succeeded.md) | update | Marks a product publish as succeeded in Printify. |
| [Unpublish Product](actions/unpublish-product.md) | update | Unpublishes a product in Printify. |
| [Update Product](actions/update-product.md) | update | Updates a product in Printify. |

### Shippingquote

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Order Shipping](actions/calculate-order-shipping.md) | read | Calculates order shipping in Printify. |

### Shop

| Action | Operation | Description |
| --- | --- | --- |
| [Disconnect Shop Connection](actions/disconnect-shop-connection.md) | delete | Disconnects a Printify shop connection. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Blueprint Shipping](actions/get-blueprint-shipping.md) | read | Retrieves blueprint shipping details from Printify. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from Printify. |
| [Get Print Provider](actions/get-print-provider.md) | read | Retrieves a print provider from Printify. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Printify. |
| [Get Product GPSR](actions/get-product-gpsr.md) | read | Retrieves a product's GPSR information from Printify. |
| [Get Upload](actions/get-upload.md) | read | Retrieves an upload from Printify. |
| [List Blueprint Print Providers](actions/list-blueprint-print-providers.md) | read | Retrieves blueprint print providers from Printify. |
| [List Blueprint Variants](actions/list-blueprint-variants.md) | read | Retrieves blueprint variants from Printify. |
| [List Blueprints](actions/list-blueprints.md) | read | Retrieves blueprints from Printify. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from a Printify shop. |
| [List Print Providers](actions/list-print-providers.md) | read | Retrieves print providers from Printify. |
| [List Products](actions/list-products.md) | read | Retrieves products from a Printify shop. |
| [List Shops](actions/list-shops.md) | read | Retrieves shops from Printify. |
| [List Uploads](actions/list-uploads.md) | read | Retrieves uploads from Printify. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from a Printify shop. |

### Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Archive Upload](actions/archive-upload.md) | update | Archives an uploaded image in Printify. |
| [Upload Image](actions/upload-image.md) | create | Uploads an image to Printify. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook in Printify. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from Printify. |
| [Update Webhook](actions/update-webhook.md) | update | Updates a webhook in Printify. |

### Webhooksimulation

| Action | Operation | Description |
| --- | --- | --- |
| [Simulate Webhook](actions/simulate-webhook.md) | update | Simulates a webhook in Printify. |

