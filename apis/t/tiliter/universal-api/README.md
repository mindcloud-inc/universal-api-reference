# <img src="https://images.mindcloud.co/apps/icons/favicon-developer-tiliter-com-48x48_1775855825085.png" alt="Tiliter logo" width="28" height="28"> Tiliter: Universal API

Tiliter Recognition API for stores, devices, products, mappings, stock, and recognition event reporting.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tiliter/latest
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.tiliter.com
- **Vendor API docs:** https://developer.tiliter.com/reference/index

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Health Check](actions/health-check.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tiliter/actions/health-check/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create Device](actions/create-device.md) | create | Creates a device in the Tiliter Recognition API. |
| [Create Or Update Products Batch](actions/create-or-update-products-batch.md) | create | Creates or updates products in Tiliter in a batch. |
| [Create Product](actions/create-product.md) | create | Creates a product in the Tiliter Recognition API. |
| [Create Product Mapping](actions/create-product-mapping.md) | create | Creates a product mapping in the Tiliter Recognition API. |
| [Create Product Sample](actions/create-product-sample.md) | create | Creates a product sample in the Tiliter Recognition API. |
| [Create Recognition Request](actions/create-recognition-request.md) | create | Creates a recognition request in the Tiliter Recognition API. |
| [Create Selection Report](actions/create-selection-report.md) | create | Creates a selection report in the Tiliter Recognition API. |
| [Create Store](actions/create-store.md) | create | Creates a store in the Tiliter Recognition API. |
| [Create Transaction Event](actions/create-transaction-event.md) | create | Creates a transaction event in the Tiliter Recognition API. |
| [Create Transaction Events Batch](actions/create-transaction-events-batch.md) | create | Creates transaction events in Tiliter in a batch. |
| [Delete Device](actions/delete-device.md) | delete | Deletes a device from the Tiliter Recognition API. |
| [Delete Product](actions/delete-product.md) | delete | Deletes a product from the Tiliter Recognition API. |
| [Delete Product Mapping](actions/delete-product-mapping.md) | delete | Deletes a product mapping from the Tiliter Recognition API. |
| [Delete Product Sample](actions/delete-product-sample.md) | delete | Deletes a product sample from the Tiliter Recognition API. |
| [Delete Store](actions/delete-store.md) | delete | Deletes a store from the Tiliter Recognition API. |
| [Get Device](actions/get-device.md) | read | Retrieves a device from the Tiliter Recognition API. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from the Tiliter Recognition API. |
| [Get Product Mapping](actions/get-product-mapping.md) | read | Retrieves a product mapping from the Tiliter Recognition API. |
| [Get Product Sample](actions/get-product-sample.md) | read | Retrieves a product sample from the Tiliter Recognition API. |
| [Get Store](actions/get-store.md) | read | Retrieves a store from the Tiliter Recognition API. |
| [Get Store Stock](actions/get-store-stock.md) | read | Retrieves store stock from the Tiliter Recognition API. |
| [Health Check](actions/health-check.md) | read | Retrieves the Tiliter Recognition API health status. |
| [List Archetypes](actions/list-archetypes.md) | read | Retrieves archetypes from the Tiliter Recognition API. |
| [List Devices](actions/list-devices.md) | read | Retrieves devices from the Tiliter Recognition API. |
| [List Product Mappings](actions/list-product-mappings.md) | read | Retrieves product mappings from the Tiliter Recognition API. |
| [List Products](actions/list-products.md) | read | Retrieves products from the Tiliter Recognition API. |
| [List Stores](actions/list-stores.md) | read | Retrieves stores from the Tiliter Recognition API. |
| [Update Device](actions/update-device.md) | update | Updates a device in the Tiliter Recognition API. |
| [Update Product](actions/update-product.md) | update | Updates a product in the Tiliter Recognition API. |
| [Update Product Mapping](actions/update-product-mapping.md) | update | Updates a product mapping in the Tiliter Recognition API. |
| [Update Store](actions/update-store.md) | update | Updates a store in the Tiliter Recognition API. |
| [Update Store Stock](actions/update-store-stock.md) | update | Updates store stock in the Tiliter Recognition API. |

