# <img src="https://images.mindcloud.co/apps/icons/kladana_1776786633518.png" alt="Kladana logo" width="28" height="28"> Kladana: Universal API

Kladana is a cloud ERP platform for inventory, sales, purchases, warehouses, manufacturing, CRM records, and operational reporting.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/kladana/latest
- **Category:** Commerce
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.kladana.com/
- **Vendor API docs:** https://dev.kladana.com/doc/api/remap/1.2/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Employee Context](actions/get-current-employee-context.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kladana/actions/get-current-employee-context/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Assortment

| Action | Operation | Description |
| --- | --- | --- |
| [List Assortment](actions/list-assortment.md) | read | Lists assortment items in your Kladana account. |

### Batch

| Action | Operation | Description |
| --- | --- | --- |
| [List Batches](actions/list-batches.md) | read | Lists batches in your Kladana account. |

### Brief Stock Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Brief Stock Report](actions/get-brief-stock-report.md) | read | Retrieves the brief stock report from Kladana. |

### Bundle

| Action | Operation | Description |
| --- | --- | --- |
| [List Bundles](actions/list-bundles.md) | read | Lists bundles in your Kladana account. |

### Company Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Settings](actions/get-company-settings.md) | read | Retrieves company settings details from Kladana. |

### Contract

| Action | Operation | Description |
| --- | --- | --- |
| [List Contracts](actions/list-contracts.md) | read | Lists contracts in your Kladana account. |

### Counterparty

| Action | Operation | Description |
| --- | --- | --- |
| [Get Counterparty](actions/get-counterparty.md) | read | Retrieves a counterparty record from Kladana. |
| [List Counterparties](actions/list-counterparties.md) | read | Lists counterparties in your Kladana account. |

### Counterparty Indicators

| Action | Operation | Description |
| --- | --- | --- |
| [Get Counterparty Indicators](actions/get-counterparty-indicators.md) | read | Retrieves counterparty indicators report from Kladana. |

### Counterparty Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Counterparty Metadata](actions/get-counterparty-metadata.md) | read | Retrieves counterparty metadata details from Kladana. |

### Country

| Action | Operation | Description |
| --- | --- | --- |
| [List Countries](actions/list-countries.md) | read | Lists countries in your Kladana account. |

### Currency

| Action | Operation | Description |
| --- | --- | --- |
| [List Currencies](actions/list-currencies.md) | read | Lists currencies in your Kladana account. |

### Employee

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Employee Context](actions/get-current-employee-context.md) | read | Retrieves current employee context from Kladana. |
| [List Employees](actions/list-employees.md) | read | Lists employees in your Kladana account. |

### Incoming Payment

| Action | Operation | Description |
| --- | --- | --- |
| [List Incoming Payments](actions/list-incoming-payments.md) | read | Lists incoming payments in your Kladana account. |

### Inventory Count

| Action | Operation | Description |
| --- | --- | --- |
| [List Inventory Counts](actions/list-inventory-counts.md) | read | Lists inventory counts in your Kladana account. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read | Lists organizations in your Kladana account. |

### Outgoing Payment

| Action | Operation | Description |
| --- | --- | --- |
| [List Outgoing Payments](actions/list-outgoing-payments.md) | read | Lists outgoing payments in your Kladana account. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read | Retrieves a product record from Kladana. |
| [List Products](actions/list-products.md) | read | Lists products in your Kladana account. |

### Product Directory Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Directory Settings](actions/get-product-directory-settings.md) | read | Retrieves product directory settings from Kladana. |

### Product Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Groups](actions/list-product-groups.md) | read | Lists product groups in your Kladana account. |

### Product Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Metadata](actions/get-product-metadata.md) | read | Retrieves product metadata details from Kladana. |

### Product Variant

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Variants](actions/list-product-variants.md) | read | Lists product variants in your Kladana account. |

### Product Variant Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Variant Metadata](actions/get-product-variant-metadata.md) | read | Retrieves product variant metadata from Kladana. |

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [List Projects](actions/list-projects.md) | read | Lists projects in your Kladana account. |

### Purchase Order

| Action | Operation | Description |
| --- | --- | --- |
| [List Purchase Orders](actions/list-purchase-orders.md) | read | Lists purchase orders in your Kladana account. |

### Receiving

| Action | Operation | Description |
| --- | --- | --- |
| [List Receivings](actions/list-receivings.md) | read | Lists receivings in your Kladana account. |

### Sales Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [List Sales Invoices](actions/list-sales-invoices.md) | read | Lists sales invoices in your Kladana account. |

### Sales Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Sales Order](actions/get-sales-order.md) | read | Retrieves a sales order from Kladana. |
| [List Sales Orders](actions/list-sales-orders.md) | read | Lists sales orders in your Kladana account. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [Get Service](actions/get-service.md) | read | Retrieves a service record from Kladana. |
| [List Services](actions/list-services.md) | read | Lists services in your Kladana account. |

### Shipment

| Action | Operation | Description |
| --- | --- | --- |
| [Get Shipment](actions/get-shipment.md) | read | Retrieves a shipment record from Kladana. |
| [List Shipments](actions/list-shipments.md) | read | Lists shipments in your Kladana account. |

### Stock Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Advanced Stock Report](actions/get-advanced-stock-report.md) | read | Retrieves the advanced stock report from Kladana. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Subscription](actions/get-company-subscription.md) | read | Retrieves company subscription details from Kladana. |

### Supplier Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [List Supplier Invoices](actions/list-supplier-invoices.md) | read | Lists supplier invoices in your Kladana account. |

### Unit Of Measure

| Action | Operation | Description |
| --- | --- | --- |
| [List Units Of Measure](actions/list-units-of-measure.md) | read | Lists units of measure in Kladana. |

### Warehouse

| Action | Operation | Description |
| --- | --- | --- |
| [List Warehouses](actions/list-warehouses.md) | read | Lists warehouses in your Kladana account. |

