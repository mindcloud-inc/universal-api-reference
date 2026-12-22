# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-04-22-as-15_1776881336551.png" alt="Infoplus logo" width="28" height="28"> Infoplus: Universal API

Infoplus WMS API wrapper for warehouse operations, inventory, orders, shipments, receiving, fulfillment, and supporting reference data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/infoplus/latest
- **Category:** Commerce
- **Actions:** 115
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.infopluscommerce.com
- **Vendor API docs:** https://developer.infopluscommerce.com/api/reference/v3.0/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Search Items](actions/search-items.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/infoplus/actions/search-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (115)

### Aisle

| Action | Operation | Description |
| --- | --- | --- |
| [Create Aisle](actions/create-aisle.md) | create | Creates a new aisle in Infoplus. |
| [Delete Aisle](actions/delete-aisle.md) | delete | Deletes an existing aisle from Infoplus. |
| [Search Aisles](actions/search-aisles.md) | read | Finds matching aisles in Infoplus. |
| [Update Aisle](actions/update-aisle.md) | update | Updates an existing aisle in Infoplus. |

### Asn

| Action | Operation | Description |
| --- | --- | --- |
| [Create ASN](actions/create-asn.md) | create | Creates a new ASN in Infoplus. |
| [Delete ASN](actions/delete-asn.md) | delete | Deletes an existing ASN from Infoplus. |
| [Search ASNs](actions/search-asns.md) | read | Finds matching ASNs in Infoplus. |
| [Update ASN](actions/update-asn.md) | update | Updates an existing ASN in Infoplus. |

### Bill Of Lading

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bill of Lading](actions/create-bill-of-lading.md) | create | Creates a new bill of lading in Infoplus. |
| [Delete Bill of Lading](actions/delete-bill-of-lading.md) | delete | Deletes an existing bill of lading from Infoplus. |
| [Search Bills of Lading](actions/search-bills-of-lading.md) | read | Finds matching bills of lading in Infoplus. |
| [Update Bill of Lading](actions/update-bill-of-lading.md) | update | Updates an existing bill of lading in Infoplus. |

### Building

| Action | Operation | Description |
| --- | --- | --- |
| [Create Building](actions/create-building.md) | create | Creates a new building in Infoplus. |
| [Delete Building](actions/delete-building.md) | delete | Deletes an existing building from Infoplus. |
| [Search Buildings](actions/search-buildings.md) | read | Finds matching buildings in Infoplus. |
| [Update Building](actions/update-building.md) | update | Updates an existing building in Infoplus. |

### Carton

| Action | Operation | Description |
| --- | --- | --- |
| [Create Carton](actions/create-carton.md) | create | Creates a new carton in Infoplus. |
| [Delete Carton](actions/delete-carton.md) | delete | Deletes an existing carton from Infoplus. |
| [Search Cartons](actions/search-cartons.md) | read | Finds matching cartons in Infoplus. |
| [Update Carton](actions/update-carton.md) | update | Updates an existing carton in Infoplus. |

### Carton Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Carton Activity](actions/create-carton-activity.md) | create | Creates a new carton activity in Infoplus. |
| [Delete Carton Activity](actions/delete-carton-activity.md) | delete | Deletes an existing carton activity from Infoplus. |
| [Search Carton Activities](actions/search-carton-activities.md) | read | Finds matching carton activities in Infoplus. |
| [Update Carton Activity](actions/update-carton-activity.md) | update | Updates an existing carton activity in Infoplus. |

### Carton Content

| Action | Operation | Description |
| --- | --- | --- |
| [Create Carton Content](actions/create-carton-content.md) | create | Creates a new carton content in Infoplus. |
| [Delete Carton Content](actions/delete-carton-content.md) | delete | Deletes an existing carton content from Infoplus. |
| [Search Carton Contents](actions/search-carton-contents.md) | read | Finds matching carton contents in Infoplus. |
| [Update Carton Content](actions/update-carton-content.md) | update | Updates an existing carton content in Infoplus. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in Infoplus. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes an existing customer from Infoplus. |
| [Search Customers](actions/search-customers.md) | read | Finds matching customers in Infoplus. |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in Infoplus. |

### External Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [Create External Shipment](actions/create-external-shipment.md) | create | Creates a new external shipment in Infoplus. |
| [Delete External Shipment](actions/delete-external-shipment.md) | delete | Deletes an existing external shipment from Infoplus. |
| [Search External Shipments](actions/search-external-shipments.md) | read | Finds matching external shipments in Infoplus. |
| [Update External Shipment](actions/update-external-shipment.md) | update | Updates an existing external shipment in Infoplus. |

### Fulfillment Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Create Fulfillment Plan](actions/create-fulfillment-plan.md) | create | Creates a new fulfillment plan in Infoplus. |
| [Delete Fulfillment Plan](actions/delete-fulfillment-plan.md) | delete | Deletes an existing fulfillment plan from Infoplus. |
| [Search Fulfillment Plans](actions/search-fulfillment-plans.md) | read | Finds matching fulfillment plans in Infoplus. |
| [Update Fulfillment Plan](actions/update-fulfillment-plan.md) | update | Updates an existing fulfillment plan in Infoplus. |

### Fulfillment Process

| Action | Operation | Description |
| --- | --- | --- |
| [Search Fulfillment Processes](actions/search-fulfillment-processes.md) | read | Finds matching fulfillment processes in Infoplus. |

### Inventory Adjustment

| Action | Operation | Description |
| --- | --- | --- |
| [Search Inventory Adjustments](actions/search-inventory-adjustments.md) | read | Finds matching inventory adjustments in Infoplus. |

### Inventory Detail

| Action | Operation | Description |
| --- | --- | --- |
| [Search Inventory Details](actions/search-inventory-details.md) | read | Finds matching inventory details in Infoplus. |

### Inventory Snapshot

| Action | Operation | Description |
| --- | --- | --- |
| [Search Inventory Snapshots](actions/search-inventory-snapshots.md) | read | Finds matching inventory snapshots in Infoplus. |

### Inventory Storage Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Inventory Storage Activity](actions/create-inventory-storage-activity.md) | create | Creates a new inventory storage activity in Infoplus. |
| [Delete Inventory Storage Activity](actions/delete-inventory-storage-activity.md) | delete | Deletes an existing inventory storage activity from Infoplus. |
| [Search Inventory Storage Activities](actions/search-inventory-storage-activities.md) | read | Finds matching inventory storage activities in Infoplus. |
| [Update Inventory Storage Activity](actions/update-inventory-storage-activity.md) | update | Updates an existing inventory storage activity in Infoplus. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item](actions/create-item.md) | create | Creates a new item in Infoplus. |
| [Delete Item](actions/delete-item.md) | delete | Deletes an existing item from Infoplus. |
| [Search Items](actions/search-items.md) | read | Finds matching items in Infoplus. |
| [Update Item](actions/update-item.md) | update | Updates an existing item in Infoplus. |

### Item Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Search Item Activities](actions/search-item-activities.md) | read | Finds matching item activities in Infoplus. |

### Item Receipt

| Action | Operation | Description |
| --- | --- | --- |
| [Search Item Receipts](actions/search-item-receipts.md) | read | Finds matching item receipts in Infoplus. |
| [Update Item Receipt](actions/update-item-receipt.md) | update | Updates an existing item receipt in Infoplus. |

### Item Receipt Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item Receipt Activity](actions/create-item-receipt-activity.md) | create | Creates a new item receipt activity in Infoplus. |
| [Delete Item Receipt Activity](actions/delete-item-receipt-activity.md) | delete | Deletes an existing item receipt activity from Infoplus. |
| [Search Item Receipt Activities](actions/search-item-receipt-activities.md) | read | Finds matching item receipt activities in Infoplus. |
| [Update Item Receipt Activity](actions/update-item-receipt-activity.md) | update | Updates an existing item receipt activity in Infoplus. |

### Kit

| Action | Operation | Description |
| --- | --- | --- |
| [Create Kit](actions/create-kit.md) | create | Creates a new kit in Infoplus. |
| [Delete Kit](actions/delete-kit.md) | delete | Deletes an existing kit from Infoplus. |
| [Search Kits](actions/search-kits.md) | read | Finds matching kits in Infoplus. |
| [Update Kit](actions/update-kit.md) | update | Updates an existing kit in Infoplus. |

### Line Of Business

| Action | Operation | Description |
| --- | --- | --- |
| [Create Line of Business](actions/create-line-of-business.md) | create | Creates a new line of business in Infoplus. |
| [Search Lines of Business](actions/search-lines-of-business.md) | read | Finds matching lines of business in Infoplus. |
| [Update Line of Business](actions/update-line-of-business.md) | update | Updates an existing line of business in Infoplus. |

### Load

| Action | Operation | Description |
| --- | --- | --- |
| [Search Loads](actions/search-loads.md) | read | Finds matching loads in Infoplus. |

### Load Content

| Action | Operation | Description |
| --- | --- | --- |
| [Search Load Contents](actions/search-load-contents.md) | read | Finds matching load contents in Infoplus. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Create Location](actions/create-location.md) | create | Creates a new location in Infoplus. |
| [Delete Location](actions/delete-location.md) | delete | Deletes an existing location from Infoplus. |
| [Search Locations](actions/search-locations.md) | read | Finds matching locations in Infoplus. |
| [Update Location](actions/update-location.md) | update | Updates an existing location in Infoplus. |

### Location Footprint

| Action | Operation | Description |
| --- | --- | --- |
| [Create Location Footprint](actions/create-location-footprint.md) | create | Creates a new location footprint in Infoplus. |
| [Delete Location Footprint](actions/delete-location-footprint.md) | delete | Deletes an existing location footprint from Infoplus. |
| [Search Location Footprints](actions/search-location-footprints.md) | read | Finds matching location footprints in Infoplus. |
| [Update Location Footprint](actions/update-location-footprint.md) | update | Updates an existing location footprint in Infoplus. |

### Low Stock

| Action | Operation | Description |
| --- | --- | --- |
| [Search Low Stock Records](actions/search-low-stock-records.md) | read | Finds matching low stock records in Infoplus. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates a new order in Infoplus. |
| [Delete Order](actions/delete-order.md) | delete | Deletes an existing order from Infoplus. |
| [Search Orders](actions/search-orders.md) | read | Finds matching orders in Infoplus. |
| [Update Order](actions/update-order.md) | update | Updates an existing order in Infoplus. |

### Order Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order Activity](actions/create-order-activity.md) | create | Creates a new order activity in Infoplus. |
| [Delete Order Activity](actions/delete-order-activity.md) | delete | Deletes an existing order activity from Infoplus. |
| [Search Order Activities](actions/search-order-activities.md) | read | Finds matching order activities in Infoplus. |
| [Update Order Activity](actions/update-order-activity.md) | update | Updates an existing order activity in Infoplus. |

### Order Line

| Action | Operation | Description |
| --- | --- | --- |
| [Search Order Lines](actions/search-order-lines.md) | read | Finds matching order lines in Infoplus. |

### Order Source

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order Source](actions/create-order-source.md) | create | Creates a new order source in Infoplus. |
| [Delete Order Source](actions/delete-order-source.md) | delete | Deletes an existing order source from Infoplus. |
| [Search Order Sources](actions/search-order-sources.md) | read | Finds matching order sources in Infoplus. |
| [Update Order Source](actions/update-order-source.md) | update | Updates an existing order source in Infoplus. |

### Parcel Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Parcel Invoice](actions/delete-parcel-invoice.md) | delete | Deletes an existing parcel invoice from Infoplus. |
| [Search Parcel Invoices](actions/search-parcel-invoices.md) | read | Finds matching parcel invoices in Infoplus. |

### Receiving Process

| Action | Operation | Description |
| --- | --- | --- |
| [Search Receiving Processes](actions/search-receiving-processes.md) | read | Finds matching receiving processes in Infoplus. |

### Receiving Worksheet

| Action | Operation | Description |
| --- | --- | --- |
| [Create Receiving Worksheet](actions/create-receiving-worksheet.md) | create | Creates a new receiving worksheet in Infoplus. |
| [Delete Receiving Worksheet](actions/delete-receiving-worksheet.md) | delete | Deletes an existing receiving worksheet from Infoplus. |
| [Search Receiving Worksheets](actions/search-receiving-worksheets.md) | read | Finds matching receiving worksheets in Infoplus. |
| [Update Receiving Worksheet](actions/update-receiving-worksheet.md) | update | Updates an existing receiving worksheet in Infoplus. |

### Replenishment

| Action | Operation | Description |
| --- | --- | --- |
| [Search Replenishments](actions/search-replenishments.md) | read | Finds matching replenishments in Infoplus. |

### Replenishment Plan

| Action | Operation | Description |
| --- | --- | --- |
| [Create Replenishment Plan](actions/create-replenishment-plan.md) | create | Creates a new replenishment plan in Infoplus. |
| [Delete Replenishment Plan](actions/delete-replenishment-plan.md) | delete | Deletes an existing replenishment plan from Infoplus. |
| [Search Replenishment Plans](actions/search-replenishment-plans.md) | read | Finds matching replenishment plans in Infoplus. |
| [Update Replenishment Plan](actions/update-replenishment-plan.md) | update | Updates an existing replenishment plan in Infoplus. |

### Return Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [Search Return Shipments](actions/search-return-shipments.md) | read | Finds matching return shipments in Infoplus. |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [Search Shipments](actions/search-shipments.md) | read | Finds matching shipments in Infoplus. |

### Vendor

| Action | Operation | Description |
| --- | --- | --- |
| [Create Vendor](actions/create-vendor.md) | create | Creates a new vendor in Infoplus. |
| [Delete Vendor](actions/delete-vendor.md) | delete | Deletes an existing vendor from Infoplus. |
| [Search Vendors](actions/search-vendors.md) | read | Finds matching vendors in Infoplus. |
| [Update Vendor](actions/update-vendor.md) | update | Updates an existing vendor in Infoplus. |

### Warehouse

| Action | Operation | Description |
| --- | --- | --- |
| [Create Warehouse](actions/create-warehouse.md) | create | Creates a new warehouse in Infoplus. |
| [Search Warehouses](actions/search-warehouses.md) | read | Finds matching warehouses in Infoplus. |
| [Update Warehouse](actions/update-warehouse.md) | update | Updates an existing warehouse in Infoplus. |

### Zone

| Action | Operation | Description |
| --- | --- | --- |
| [Create Zone](actions/create-zone.md) | create | Creates a new zone in Infoplus. |
| [Delete Zone](actions/delete-zone.md) | delete | Deletes an existing zone from Infoplus. |
| [Search Zones](actions/search-zones.md) | read | Finds matching zones in Infoplus. |
| [Update Zone](actions/update-zone.md) | update | Updates an existing zone in Infoplus. |

