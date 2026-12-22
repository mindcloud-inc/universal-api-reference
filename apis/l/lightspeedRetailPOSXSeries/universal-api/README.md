# <img src="https://images.mindcloud.co/apps/icons/lightspeed-retail-x_1774886544038.jpeg" alt="Lightspeed Retail POS (X-Series) logo" width="28" height="28"> Lightspeed Retail POS (X-Series): Universal API

Manage products, customers, sales, suppliers, and stores

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/lightspeedRetailPOSXSeries/latest
- **Category:** Commerce
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.lightspeedhq.com/pos/retail/
- **Vendor API docs:** https://x-series-api.lightspeedhq.com/docs/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Retailer](actions/get-retailer.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lightspeedRetailPOSXSeries/actions/get-retailer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (23)

### Companies

| Action | Operation | Description |
| --- | --- | --- |
| [Get Retailer](actions/get-retailer.md) | read | Retrieves retailer information from Lightspeed Retail POS (X-Series). |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a new customer in Lightspeed Retail POS (X-Series). |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Lightspeed Retail POS (X-Series). |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Lightspeed Retail POS (X-Series). |
| [Update Customer](actions/update-customer.md) | update | Updates an existing customer in Lightspeed Retail POS (X-Series). |

### Locations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Outlet](actions/get-outlet.md) | read | Retrieves an outlet from Lightspeed Retail POS (X-Series). |
| [List Outlets](actions/list-outlets.md) | read | Retrieves outlets from Lightspeed Retail POS (X-Series). |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Lightspeed Retail POS (X-Series). |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Lightspeed Retail POS (X-Series). |
| [List Products](actions/list-products.md) | read | Retrieves products from Lightspeed Retail POS (X-Series). |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [List Sales](actions/list-sales.md) | read | Retrieves sales from Lightspeed Retail POS (X-Series). |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Register](actions/get-register.md) | read | Retrieves a register from Lightspeed Retail POS (X-Series). |
| [List Registers](actions/list-registers.md) | read | Retrieves registers from Lightspeed Retail POS (X-Series). |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Lightspeed Retail POS (X-Series). |
| [Get User](actions/get-user.md) | read | Retrieves a user from Lightspeed Retail POS (X-Series). |
| [List Users](actions/list-users.md) | read | Retrieves users from Lightspeed Retail POS (X-Series). |

### Vendors

| Action | Operation | Description |
| --- | --- | --- |
| [Create Supplier](actions/create-supplier.md) | create | Creates a new supplier in Lightspeed Retail POS (X-Series). |
| [Get Supplier](actions/get-supplier.md) | read | Retrieves a supplier from Lightspeed Retail POS (X-Series). |
| [List Suppliers](actions/list-suppliers.md) | read | Retrieves suppliers from Lightspeed Retail POS (X-Series). |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Lightspeed Retail POS (X-Series). |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from Lightspeed Retail POS (X-Series). |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Lightspeed Retail POS (X-Series). |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Lightspeed Retail POS (X-Series). |

