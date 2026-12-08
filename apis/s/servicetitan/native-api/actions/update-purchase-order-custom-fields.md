# Update Purchase Order Custom Fields with ServiceTitan

## Endpoint

- **Method:** `PATCH`
- **Path:** `inventory/v2/tenant/{tenant}/purchase-orders/custom-fields`
- **Base URL:** `https://{baseUrl}/`
- **Official documentation:** [Update Purchase Order Custom Fields](https://developer.servicetitan.io/docs/apis/tenant-inventory-v2/endpoints/PurchaseOrders_UpdateCustomFields)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `operations[]` | body | `array` | yes | List of { objectId: purchase order ID, customFields: [{ name, value }] }. To mark a PO as exported, send customFields [{ "name": "accountingsystemsyncstatus", "value": "synced" }]. |
