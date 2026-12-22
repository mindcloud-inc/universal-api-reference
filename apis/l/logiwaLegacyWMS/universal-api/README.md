# <img src="https://images.mindcloud.co/apps/icons/logiwa-legacy-wms-icon_1782393874174.png" alt="Logiwa Legacy WMS logo" width="28" height="28"> Logiwa Legacy WMS: Universal API

Logiwa Legacy WMS through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/logiwaLegacyWMS/latest
- **Category:** Commerce
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor API docs:** https://developer.logiwa.com/?id=5df0da39e6466c2eec992f3f

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Pack Types (SEARCH)](actions/get-pack-type-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/logiwaLegacyWMS/actions/get-pack-type-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

### Inventories

| Action | Operation | Description |
| --- | --- | --- |
| [List Inventory](actions/list-inventory.md) | read |  |
| [List Inventory Stock Levels](actions/list-inventory-stock-levels.md) | read | By using this endpoint, the users can obtain their current inventories based on the locations and also they may obtain some attributes such… |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [List Locations](actions/list-locations.md) | read |  |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get a Product ID](actions/get-a-product-id.md) | create |  |
| [List Pack Types (SEARCH)](actions/get-pack-type-info.md) | read | By using these endpoints, the users can obtain all the information that is related to the pack types of the items. To obtain this… |
| [List Pack Types (GET)](actions/list-pack-types-get.md) | read | By using these endpoints, the users can obtain all the information that is related to the pack types of the items. To obtain this… |
| [List Shipment Info - Import](actions/list-shipment-info-import.md) | create |  |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read |  |
| [Update Receipt Order Detail](actions/update-receipt-order-detail.md) | create | By using this endpoint, users can UPDATE the details of receipt orders if the ID field exists in the endpoint request. Users can CREATE… |

### Purchase Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Insert Purchase Order](actions/insert-purchase-order.md) | create | By using this endpoint, the users can create single or multiple purchase orders with lines. All the products used should be defined in the… |
| [List Purchase Orders](actions/list-purchase-orders.md) | read | By using this endpoint, the users can obtain the list of all the purchase orders based on the entered criteria. |

### Receipt Order

| Action | Operation | Description |
| --- | --- | --- |
| [Insert Receipt Order](actions/insert-receipt-order.md) | create |  |
| [List Receipt Orders](actions/list-receipt-orders.md) | read |  |

### Return Items

| Action | Operation | Description |
| --- | --- | --- |
| [Get Receipt Report](actions/get-receipt-report.md) | create | By using this endpoint, the users can obtain the receipt records. |

### Shipment Order

| Action | Operation | Description |
| --- | --- | --- |
| [Insert Shipment Order](actions/insert-shipment-order.md) | create |  |
| [List Shipment Orders](actions/list-shipment-orders.md) | read |  |

