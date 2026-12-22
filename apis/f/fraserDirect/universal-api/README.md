# <img src="https://mindcloud.imgix.net/apps/icons/download_1781285392080.jpeg" alt="Fraser Direct logo" width="28" height="28"> Fraser Direct: Universal API

Fraser Direct warehouse management and fulfillment API for orders, shipment lookups, inventory, purchase orders, and inventory adjustments.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fraserDirect/latest
- **Category:** Commerce / Supply Chain
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.fraserdirect.ca/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get inventory](actions/get-inventory.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fraserDirect/actions/get-inventory/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupByLot": "N",
    "includeInPick": "N"
  }
}'
```

## Actions (7)

### Inventory Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get inventory](actions/get-inventory.md) | read |  |
| [Get inventory adjustments](actions/get-inventory-adjustments.md) | read |  |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create order](actions/create-order.md) | create |  |
| [Create purchase order](actions/create-purchase-order.md) | create |  |
| [Get order information](actions/get-order-information.md) | read |  |

### Shipments

| Action | Operation | Description |
| --- | --- | --- |
| [Get order shipping information](actions/get-order-shipping-information.md) | read |  |
| [Get purchase order information](actions/get-purchase-order-information.md) | read |  |

