# <img src="https://images.mindcloud.co/apps/icons/catalog-machine_1775149990187.png" alt="Catalog Machine logo" width="28" height="28"> Catalog Machine: Universal API

Catalog Machine helps teams manage product catalogs and automate product, order, and catalog workflows via REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/catalogMachine/latest
- **Category:** Commerce
- **Actions:** 13
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.catalogmachine.com
- **Vendor API docs:** https://help.catalogmachine.com/en/collections/1889860-automation-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Products](actions/list-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/catalogMachine/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (13)

### Catalog

| Action | Operation | Description |
| --- | --- | --- |
| [List Catalogs](actions/list-catalogs.md) | read | Retrieves all catalogs from Catalog Machine. |
| [Rebuild Catalog PDF](actions/rebuild-catalog-pdf.md) | create | Starts a catalog PDF rebuild job in Catalog Machine. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read | Retrieves all categories from Catalog Machine. |

### Csv

| Action | Operation | Description |
| --- | --- | --- |
| [Import CSV Content](actions/import-csv-content.md) | create | Starts a CSV import job in Catalog Machine. |

### Job

| Action | Operation | Description |
| --- | --- | --- |
| [Get Import Job Status](actions/get-import-job-status.md) | read | Retrieves import job status from Catalog Machine. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [List Orders](actions/list-orders.md) | read | Retrieves all orders from Catalog Machine. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Product](actions/delete-product.md) | delete | Deletes a product from Catalog Machine. |
| [Delete Products (Bulk)](actions/delete-products-bulk.md) | delete | Deletes multiple products from Catalog Machine. |
| [Get Product](actions/get-product.md) | read | Retrieves a product by code from Catalog Machine. |
| [List Products](actions/list-products.md) | read | Retrieves all products from Catalog Machine. |
| [Upsert Product](actions/upsert-product.md) | update | Creates or updates a product in Catalog Machine. |
| [Upsert Products (Bulk)](actions/upsert-products-bulk.md) | update | Creates or updates multiple products in Catalog Machine. |

### Shopify

| Action | Operation | Description |
| --- | --- | --- |
| [Start Shopify Import](actions/start-shopify-import.md) | create | Starts a Shopify import job in Catalog Machine. |

