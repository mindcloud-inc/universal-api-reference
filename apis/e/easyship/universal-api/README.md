# <img src="https://images.mindcloud.co/apps/icons/images_1773960184395.png" alt="Easyship logo" width="28" height="28"> Easyship: Universal API

Easyship shipping and logistics platform for rates, shipments, pickups, tracking, shipping rules, and fulfillment operations.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/easyship/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.easyship.com
- **Vendor API docs:** https://developers.easyship.com/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Information](actions/get-account-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyship/actions/get-account-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Information](actions/get-account-information.md) | read | Retrieves current account information from Easyship. |

### Address

| Action | Operation | Description |
| --- | --- | --- |
| [Create Address](actions/create-address.md) | create | Creates a new address in Easyship. |
| [List Addresses](actions/list-addresses.md) | read | Retrieves a list of addresses from Easyship. |
| [Update Address](actions/update-address.md) | update | Updates an existing address in Easyship. |

### Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Create Batch of Labels](actions/create-batch-of-labels.md) | create | Creates a batch of shipment labels in Easyship. |

### Courier

| Action | Operation | Description |
| --- | --- | --- |
| [List Couriers](actions/list-couriers.md) | read | Retrieves a list of couriers from Easyship. |

### Courier Service

| Action | Operation | Description |
| --- | --- | --- |
| [List Courier Services](actions/list-courier-services.md) | read | Retrieves a list of courier services from Easyship. |

### Pickup

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Pickup](actions/cancel-pickup.md) | update | Cancels a pickup in Easyship. |
| [Create Pickup](actions/create-pickup.md) | create | Creates a new pickup in Easyship. |
| [List Pickups](actions/list-pickups.md) | read | Retrieves a list of pickups from Easyship. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Easyship. |
| [List Products](actions/list-products.md) | read | Retrieves a list of products from Easyship. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in Easyship. |

### Rate

| Action | Operation | Description |
| --- | --- | --- |
| [Request Rates](actions/request-rates.md) | read | Retrieves shipping rates from Easyship. |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Shipment](actions/cancel-shipment.md) | update | Cancels a shipment in Easyship. |
| [Create Shipment](actions/create-shipment.md) | create | Creates a new shipment in Easyship. |
| [Get Shipment](actions/get-shipment.md) | read | Retrieves a shipment from Easyship. |
| [List Shipments](actions/list-shipments.md) | read | Retrieves a list of shipments from Easyship. |
| [Update Shipment](actions/update-shipment.md) | update | Updates an existing shipment in Easyship. |

### Shipmenttracking

| Action | Operation | Description |
| --- | --- | --- |
| [List Shipment Trackings](actions/list-shipment-trackings.md) | read | Retrieves shipment tracking history from Easyship. |

### Shippingrule

| Action | Operation | Description |
| --- | --- | --- |
| [Create Shipping Rule](actions/create-shipping-rule.md) | create | Creates a new shipping rule in Easyship. |
| [Get Shipping Rule](actions/get-shipping-rule.md) | read | Retrieves a shipping rule from Easyship. |
| [List Shipping Rules](actions/list-shipping-rules.md) | read | Retrieves a list of shipping rules from Easyship. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves a list of webhooks from Easyship. |

