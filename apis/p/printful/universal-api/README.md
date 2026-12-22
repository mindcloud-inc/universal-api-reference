# <img src="https://images.mindcloud.co/apps/icons/printful-icon_1775850182425.png" alt="Printful logo" width="28" height="28"> Printful: Universal API

Printful is a print-on-demand and warehousing platform. Use this app to manage stores, products, product templates, orders, files, shipping estimates, webhooks, warehouse products, and reporting through the Printful API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/printful/latest
- **Category:** Commerce
- **Actions:** 55
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.printful.com
- **Vendor API docs:** https://developers.printful.com/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Stores](actions/list-stores.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/printful/actions/list-stores/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (55)

### Approval Sheet

| Action | Operation | Description |
| --- | --- | --- |
| [Create Approval Sheet](actions/create-approval-sheet.md) | create | Approves a design by creating a Printful approval sheet. |
| [Get Approval Sheets](actions/get-approval-sheets.md) | read | Retrieves approval sheets from your Printful account. |
| [Submit Approval Sheet Changes](actions/submit-approval-sheet-changes.md) | update | Submits changes to a Printful approval sheet. |

### Catalog Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Catalog Product](actions/get-catalog-product.md) | read | Retrieves a product from the Printful catalog. |
| [List Catalog Products](actions/list-catalog-products.md) | read | Retrieves products from the Printful catalog. |

### Catalog Variant

| Action | Operation | Description |
| --- | --- | --- |
| [Get Catalog Variant](actions/get-catalog-variant.md) | read | Retrieves a catalog variant from Printful. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Category](actions/get-category.md) | read | Retrieves a product category from the Printful catalog. |
| [List Categories](actions/list-categories.md) | read | Retrieves product categories from the Printful catalog. |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read | Retrieves supported country codes from Printful. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Add File](actions/add-file.md) | create | Adds a file to the Printful library. |
| [Get File](actions/get-file.md) | read | Retrieves a file from the Printful library. |

### Mockup Printfile

| Action | Operation | Description |
| --- | --- | --- |
| [Get Mockup Printfiles](actions/get-mockup-printfiles.md) | read | Retrieves variant printfiles for Printful mockup generation. |

### Mockup Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Mockup Task](actions/create-mockup-task.md) | create | Creates a mockup generation task in Printful. |
| [Get Mockup Task](actions/get-mockup-task.md) | read | Retrieves a Printful mockup generation task result. |

### Mockup Template

| Action | Operation | Description |
| --- | --- | --- |
| [Get Mockup Templates](actions/get-mockup-templates.md) | read | Retrieves layout templates for Printful mockup generation. |

### Oauth Scope

| Action | Operation | Description |
| --- | --- | --- |
| [List OAuth Scopes](actions/list-o-auth-scopes.md) | read | Retrieves available OAuth scopes for a Printful token. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Order](actions/cancel-order.md) | delete | Cancels an existing order in Printful. |
| [Confirm Order](actions/confirm-order.md) | update | Confirms a draft Printful order for fulfillment. |
| [Create Order](actions/create-order.md) | create | Creates a new order in Printful. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from your Printful account. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from your Printful account. |
| [Update Order](actions/update-order.md) | update | Updates an existing order in Printful. |

### Order Cost Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Estimate Order Costs](actions/estimate-order-costs.md) | read | Estimates costs for a Printful order draft. |

### Packing Slip

| Action | Operation | Description |
| --- | --- | --- |
| [Change Packing Slip](actions/change-packing-slip.md) | update | Updates the packing slip for a Printful store. |

### Product Size Guide

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Size Guide](actions/get-product-size-guide.md) | read | Retrieves a size guide for a Printful catalog product. |

### Product Template

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Product Template](actions/delete-product-template.md) | delete | Deletes a product template from Printful. |
| [Get Product Template](actions/get-product-template.md) | read | Retrieves a product template from your Printful account. |
| [List Product Templates](actions/list-product-templates.md) | read | Retrieves product templates from your Printful account. |

### Shipping Rate

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Shipping Rates](actions/calculate-shipping-rates.md) | read | Calculates shipping rates for a Printful shipment. |

### Statistics Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Statistics](actions/get-statistics.md) | read | Retrieves account statistics from your Printful account. |

### Store

| Action | Operation | Description |
| --- | --- | --- |
| [Get Store](actions/get-store.md) | read | Retrieves a store from your Printful account. |
| [List Stores](actions/list-stores.md) | read | Retrieves stores available in your Printful account. |

### Store Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Store Product](actions/create-store-product.md) | create | Creates a new sync product in a Printful store. |
| [Delete Store Product](actions/delete-store-product.md) | delete | Deletes a sync product from a Printful store. |
| [Get Store Product](actions/get-store-product.md) | read | Retrieves a sync product from a Printful store. |
| [List Store Products](actions/list-store-products.md) | read | Retrieves sync products from a Printful store. |
| [Update Store Product](actions/update-store-product.md) | update | Updates a sync product in a Printful store. |

### Store Variant

| Action | Operation | Description |
| --- | --- | --- |
| [Create Store Variant](actions/create-store-variant.md) | create | Creates a new sync variant in a Printful store. |
| [Delete Store Variant](actions/delete-store-variant.md) | delete | Deletes a sync variant from a Printful store. |
| [Get Store Variant](actions/get-store-variant.md) | read | Retrieves a sync variant from a Printful store. |
| [Update Store Variant](actions/update-store-variant.md) | update | Updates a sync variant in a Printful store. |

### Sync Product

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Sync Product](actions/delete-sync-product.md) | delete | Deletes a synced product from your Printful integrations. |
| [Get Sync Product](actions/get-sync-product.md) | read | Retrieves a synced product from your Printful integrations. |
| [List Sync Products](actions/list-sync-products.md) | read | Retrieves synced products from your Printful integrations. |

### Sync Variant

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Sync Variant](actions/delete-sync-variant.md) | delete | Deletes a synced variant from your Printful integrations. |
| [Get Sync Variant](actions/get-sync-variant.md) | read | Retrieves a synced variant from your Printful integrations. |
| [Update Sync Variant](actions/update-sync-variant.md) | update | Updates a synced variant in your Printful integrations. |

### Tax Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Tax Countries](actions/list-tax-countries.md) | read | Retrieves countries available for Printful tax calculations. |

### Tax Rate

| Action | Operation | Description |
| --- | --- | --- |
| [Calculate Tax Rates](actions/calculate-tax-rates.md) | read | Calculates tax rates for a Printful order. |

### Thread Color Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [Suggest Thread Colors](actions/suggest-thread-colors.md) | read | Retrieves suggested thread colors from an image in Printful. |

### Warehouse Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Warehouse Product](actions/get-warehouse-product.md) | read | Retrieves a warehouse product from your Printful account. |
| [List Warehouse Products](actions/list-warehouse-products.md) | read | Retrieves warehouse products from your Printful account. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates webhook configuration in your Printful account. |
| [Disable Webhook](actions/disable-webhook.md) | delete | Disables webhook support in your Printful account. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhook configuration from your Printful account. |

