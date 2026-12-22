# <img src="https://images.mindcloud.co/apps/icons/hiboutik_1775157884580.png" alt="Hiboutik logo" width="28" height="28"> Hiboutik: Universal API

Hiboutik is a cloud point-of-sale platform for retail and hospitality businesses. Use this app to manage catalog data, customers, inventory, sales, kitchen operations, reporting, and store settings through the Hiboutik REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/hiboutik/latest
- **Category:** Commerce
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.hiboutik.com/
- **Vendor API docs:** https://mindcloudhiboutik20260402.hiboutik.com/docapi/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Brands](actions/list-brands.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hiboutik/actions/list-brands/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Brand

| Action | Operation | Description |
| --- | --- | --- |
| [List Brands](actions/list-brands.md) | read | Retrieves product brands from Hiboutik. |

### Calendar Event

| Action | Operation | Description |
| --- | --- | --- |
| [Get Calendar Event](actions/get-calendar-event.md) | read | Retrieves a calendar event from Hiboutik. |
| [List Calendar Events](actions/list-calendar-events.md) | read | Retrieves calendar events for a specific date in Hiboutik. |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Categories](actions/list-categories.md) | read | Retrieves product categories from Hiboutik. |

### Cooking Station

| Action | Operation | Description |
| --- | --- | --- |
| [List Kitchen Cooking Stations](actions/list-kitchen-cooking-stations.md) | read | Retrieves kitchen cooking stations from Hiboutik. |

### Credit Note

| Action | Operation | Description |
| --- | --- | --- |
| [List Pending Credit Notes](actions/list-pending-credit-notes.md) | read | Retrieves pending credit notes for a store in Hiboutik. |

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Hiboutik. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Hiboutik. |

### Customer Address

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Address](actions/get-customer-address.md) | read | Retrieves a customer address from Hiboutik. |

### Kitchen Sale

| Action | Operation | Description |
| --- | --- | --- |
| [List Kitchen Open Tables](actions/list-kitchen-open-tables.md) | read | Retrieves pending kitchen sales from Hiboutik. |

### Modifier

| Action | Operation | Description |
| --- | --- | --- |
| [List Modifiers](actions/list-modifiers.md) | read | Retrieves modifiers from Hiboutik. |

### Payment Type

| Action | Operation | Description |
| --- | --- | --- |
| [List Payment Types](actions/list-payment-types.md) | read | Retrieves payment types for a store in Hiboutik. |

### Prepaid Purchase

| Action | Operation | Description |
| --- | --- | --- |
| [List Customer Prepaid Purchase Lines](actions/list-customer-prepaid-purchase-lines.md) | read | Retrieves prepaid purchase lines for a customer in Hiboutik. |
| [List Prepaid Purchase Lines](actions/list-prepaid-purchase-lines.md) | read | Retrieves prepaid purchase lines from Hiboutik. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Hiboutik. |
| [List Products](actions/list-products.md) | read | Retrieves products from Hiboutik. |
| [Search Products By Barcode](actions/search-products-by-barcode.md) | read | Finds products in Hiboutik by barcode. |
| [Search Products By Name](actions/search-products-by-name.md) | read | Finds products in Hiboutik by name. |

### Product Barcode

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Barcode](actions/get-product-barcode.md) | read | Retrieves a product barcode from Hiboutik. |

### Product Purchase History

| Action | Operation | Description |
| --- | --- | --- |
| [List Product Purchased History](actions/list-product-purchased-history.md) | read | Retrieves purchased product history from Hiboutik. |

### Products Purchased Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Products Purchased](actions/list-products-purchased.md) | read | Retrieves purchased products for a specific date in Hiboutik. |

### Products Returned Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Products Returned](actions/list-products-returned.md) | read | Retrieves returned products for a specific date in Hiboutik. |

### Products Sold Report

| Action | Operation | Description |
| --- | --- | --- |
| [List Products Sold](actions/list-products-sold.md) | read | Retrieves products sold for a specific date in Hiboutik. |

### Sale

| Action | Operation | Description |
| --- | --- | --- |
| [Get First Closed Sale](actions/get-first-closed-sale.md) | read | Retrieves the first closed sale for a store in Hiboutik. |
| [Get Sale](actions/get-sale.md) | read | Retrieves a sale from Hiboutik. |
| [List Closed Sales](actions/list-closed-sales.md) | read | Retrieves closed sales for a specific date in Hiboutik. |
| [List Open Sales](actions/list-open-sales.md) | read | Retrieves open sales for a store in Hiboutik. |

### Stock Order

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stock Order](actions/get-stock-order.md) | read | Retrieves a stock order from Hiboutik. |
| [List Stock Orders](actions/list-stock-orders.md) | read | Retrieves stock orders from Hiboutik. |

### Stock Order Line

| Action | Operation | Description |
| --- | --- | --- |
| [List Stock Order Details](actions/list-stock-order-details.md) | read | Retrieves stock order details from Hiboutik. |
| [List Stock Order Details on Hold](actions/list-stock-order-details-on-hold.md) | read | Retrieves on-hold stock order details from Hiboutik. |

### Stock Transfer

| Action | Operation | Description |
| --- | --- | --- |
| [Get Stock Transfer](actions/get-stock-transfer.md) | read | Retrieves a stock transfer from Hiboutik. |
| [List Stock Transfers](actions/list-stock-transfers.md) | read | Retrieves stock transfers from Hiboutik. |

### Stock Transfer Line

| Action | Operation | Description |
| --- | --- | --- |
| [List Stock Transfer Details](actions/list-stock-transfer-details.md) | read | Retrieves stock transfer details from Hiboutik. |

### Store

| Action | Operation | Description |
| --- | --- | --- |
| [List Stores](actions/list-stores.md) | read | Retrieves stores from Hiboutik. |

### Subscription

| Action | Operation | Description |
| --- | --- | --- |
| [List Subscriptions](actions/list-subscriptions.md) | read | Retrieves subscriptions from Hiboutik. |

### Supplier

| Action | Operation | Description |
| --- | --- | --- |
| [List Suppliers](actions/list-suppliers.md) | read | Retrieves suppliers from Hiboutik. |

### Tax

| Action | Operation | Description |
| --- | --- | --- |
| [List Taxes](actions/list-taxes.md) | read | Retrieves tax rates from Hiboutik. |

### Till Movement

| Action | Operation | Description |
| --- | --- | --- |
| [List Cash Movements](actions/list-cash-movements.md) | read | Retrieves monthly cash movements for a store in Hiboutik. |

### Warehouse

| Action | Operation | Description |
| --- | --- | --- |
| [List Warehouses](actions/list-warehouses.md) | read | Retrieves warehouses from Hiboutik. |

