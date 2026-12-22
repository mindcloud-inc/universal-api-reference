# <img src="https://images.mindcloud.co/apps/icons/e-rplybooks_1776093356637.png" alt="ERPLY Books logo" width="28" height="28"> ERPLY Books: Universal API

ERPLY Books lets you connect your ERPLY account to list retail master data, customers, company settings, sales documents, inventory references, and supporting accounting records through the classic ERPLY API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eRPLYBooks/latest
- **Category:** Commerce / ERP
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://erply.com
- **Vendor API docs:** https://learn-api.erply.com/requests

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Company Info](actions/get-company-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eRPLYBooks/actions/get-company-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Addresses

| Action | Operation | Description |
| --- | --- | --- |
| [Get Address Types](actions/get-address-types.md) | read | Retrieves address types from ERPLY Books. |
| [Get Addresses](actions/get-addresses.md) | read | Retrieves address records from ERPLY Books. |

### Campaigns

| Action | Operation | Description |
| --- | --- | --- |
| [Get Campaigns](actions/get-campaigns.md) | read | Retrieves campaign records from ERPLY Books. |

### Categories

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Categories](actions/get-product-categories.md) | read | Retrieves product categories from ERPLY Books. |

### Company Infos

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Info](actions/get-company-info.md) | read | Retrieves company information from ERPLY Books. |

### Connections

| Action | Operation | Description |
| --- | --- | --- |
| [Authenticate](actions/authenticate.md) | read | Authenticates an ERPLY Books connection and returns session details. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customers](actions/get-customers.md) | read | Retrieves customer records from ERPLY Books. |
| [Get Default Customer](actions/get-default-customer.md) | read | Retrieves the default customer from ERPLY Books. |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Get Purchase Documents](actions/get-purchase-documents.md) | read | Retrieves purchase documents from ERPLY Books. |
| [Get Sales Documents](actions/get-sales-documents.md) | read | Retrieves sales documents from ERPLY Books. |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Get Employees](actions/get-employees.md) | read | Retrieves employee records from ERPLY Books. |

### Groups

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Groups](actions/get-customer-groups.md) | read | Retrieves customer groups from ERPLY Books. |
| [Get Product Groups](actions/get-product-groups.md) | read | Retrieves product groups from ERPLY Books. |

### Inventory Levels

| Action | Operation | Description |
| --- | --- | --- |
| [Get Product Stock](actions/get-product-stock.md) | read | Retrieves product stock levels from ERPLY Books. |

### Payment Methods

| Action | Operation | Description |
| --- | --- | --- |
| [Get Payment Types](actions/get-payment-types.md) | read | Retrieves payment types from ERPLY Books. |

### Price Books

| Action | Operation | Description |
| --- | --- | --- |
| [Get Price Lists](actions/get-price-lists.md) | read | Retrieves price lists from ERPLY Books. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Get Products](actions/get-products.md) | read | Retrieves product records from ERPLY Books. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Projects](actions/get-projects.md) | read | Retrieves project records from ERPLY Books. |

### Reference Data

| Action | Operation | Description |
| --- | --- | --- |
| [Get Brands](actions/get-brands.md) | read | Retrieves brand records from ERPLY Books. |
| [Get Configuration Parameters](actions/get-conf-parameters.md) | read | Retrieves configuration parameters from ERPLY Books. |
| [Get Countries](actions/get-countries.md) | read | Retrieves country records from ERPLY Books. |
| [Get Currencies](actions/get-currencies.md) | read | Retrieves currency records from ERPLY Books. |
| [Get Points of Sale](actions/get-points-of-sale.md) | read | Retrieves points of sale from ERPLY Books. |
| [Get Product Priority Groups](actions/get-product-priority-groups.md) | read | Retrieves product priority groups from ERPLY Books. |
| [Get Product Units](actions/get-product-units.md) | read | Retrieves product units from ERPLY Books. |

### Services

| Action | Operation | Description |
| --- | --- | --- |
| [Get Services](actions/get-services.md) | read | Retrieves service records from ERPLY Books. |

### Tax Rates

| Action | Operation | Description |
| --- | --- | --- |
| [Get VAT Rates](actions/get-vat-rates.md) | read | Retrieves VAT rates from ERPLY Books. |

### Vendors

| Action | Operation | Description |
| --- | --- | --- |
| [Get Suppliers](actions/get-suppliers.md) | read | Retrieves supplier records from ERPLY Books. |

### Warehouses

| Action | Operation | Description |
| --- | --- | --- |
| [Get Allowed Warehouses](actions/get-allowed-warehouses.md) | read | Retrieves allowed warehouses from ERPLY Books. |
| [Get Warehouses](actions/get-warehouses.md) | read | Retrieves warehouse records from ERPLY Books. |

