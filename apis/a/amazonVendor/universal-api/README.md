# <img src="https://images.mindcloud.co/apps/icons/amazon-1_1768252974873.png" alt="Amazon Vendor logo" width="28" height="28"> Amazon Vendor: Universal API

Amazon Vendor through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/amazonVendor/latest
- **Category:** Commerce
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://developer.amazonservices.com/
- **Vendor API docs:** https://developer-docs.amazon.com/sp-api/reference/welcome-to-api-references

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Direct Fulfillment Packing Slip](actions/get-direct-fulfillment-packing-slip.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/amazonVendor/actions/get-direct-fulfillment-packing-slip/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "purchaseOrderNumber": "e.g. UvgABdBjQ"
  }
}'
```

## Actions (15)

### Inventory

| Action | Operation | Description |
| --- | --- | --- |
| [Submit Inventory Update](actions/submit-inventory-update.md) | update |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Submit Direct Fulfillment Invoices](actions/submit-direct-fulfillment-invoices.md) | create |  |

### Purchase Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Get Direct Fulfillment Packing Slip](actions/get-direct-fulfillment-packing-slip.md) | read |  |
| [Get Order](actions/get-order.md) | read |  |
| [Get Purchase Order](actions/get-purchase-order.md) | read |  |
| [Get Purchase Orders](actions/get-purchase-orders.md) | read |  |
| [List Direct Fulfillment Orders](actions/list-direct-fulfillment-orders.md) | read |  |
| [Submit Direct Fulfillment Acknowledgements](actions/submit-direct-fulfillment-acknowledgements.md) | create |  |
| [Submit Purchase Order Acknowledgements](actions/submit-purchase-order-acknowledgements.md) | create |  |

### Shipments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Direct Fulfillment Shipping Labels](actions/create-direct-fulfillment-shipping-labels.md) | create |  |
| [Get Direct Fulfillment Shipping Label](actions/get-direct-fulfillment-shipping-label.md) | read |  |
| [Submit Direct Fulfillment Shipment Confirmations](actions/submit-direct-fulfillment-shipment-confirmations.md) | create |  |
| [Submit Shipment Confirmations](actions/submit-shipment-confirmations.md) | create |  |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Get Direct Fulfillment Transaction Status](actions/get-direct-fulfillment-transaction-status.md) | read |  |
| [Get Transaction Status](actions/get-transaction-status.md) | read |  |

