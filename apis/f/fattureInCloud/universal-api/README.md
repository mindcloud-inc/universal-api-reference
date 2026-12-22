# <img src="https://images.mindcloud.co/apps/icons/elegant-ts-logo-in-vibrant-gradients_1775577017243.png" alt="Fatture in Cloud logo" width="28" height="28"> Fatture in Cloud: Universal API

Manage invoices, clients, products, and accounting documents

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fattureInCloud/latest
- **Category:** Commerce / Accounting
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.fattureincloud.it
- **Vendor API docs:** https://developers.fattureincloud.it/api-reference/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List User Companies](actions/list-user-companies.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fattureInCloud/actions/list-user-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company Info](actions/get-company-info.md) | read | Retrieves company info from Fatture in Cloud. |
| [List User Companies](actions/list-user-companies.md) | read | Retrieves the user's companies from Fatture in Cloud. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a new client in Fatture in Cloud. |
| [Delete Client](actions/delete-client.md) | delete | Deletes an existing client from Fatture in Cloud. |
| [Get Client](actions/get-client.md) | read | Retrieves a client from Fatture in Cloud. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from Fatture in Cloud. |
| [Modify Client](actions/modify-client.md) | update | Updates an existing client in Fatture in Cloud. |

### Expenses

| Action | Operation | Description |
| --- | --- | --- |
| [Create Received Document](actions/create-received-document.md) | create | Creates a new received document in Fatture in Cloud. |
| [Delete Received Document](actions/delete-received-document.md) | delete | Deletes an existing received document from Fatture in Cloud. |
| [Get Received Document](actions/get-received-document.md) | read | Retrieves a received document from Fatture in Cloud. |
| [List Received Documents](actions/list-received-documents.md) | read | Retrieves received documents from Fatture in Cloud. |
| [Modify Received Document](actions/modify-received-document.md) | update | Updates an existing received document in Fatture in Cloud. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Issued Document](actions/create-issued-document.md) | create | Creates a new issued document in Fatture in Cloud. |
| [Delete Issued Document](actions/delete-issued-document.md) | delete | Deletes an existing issued document from Fatture in Cloud. |
| [Get Issued Document](actions/get-issued-document.md) | read | Retrieves an issued document from Fatture in Cloud. |
| [List Issued Documents](actions/list-issued-documents.md) | read | Retrieves issued documents from Fatture in Cloud. |
| [Modify Issued Document](actions/modify-issued-document.md) | update | Updates an existing issued document in Fatture in Cloud. |

### Payments

| Action | Operation | Description |
| --- | --- | --- |
| [Create Receipt](actions/create-receipt.md) | create | Creates a new receipt in Fatture in Cloud. |
| [Get Receipt](actions/get-receipt.md) | read | Retrieves a receipt from Fatture in Cloud. |
| [List Receipts](actions/list-receipts.md) | read | Retrieves receipts from Fatture in Cloud. |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Fatture in Cloud. |
| [Delete Product](actions/delete-product.md) | delete | Deletes an existing product from Fatture in Cloud. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Fatture in Cloud. |
| [List Products](actions/list-products.md) | read | Retrieves products from Fatture in Cloud. |
| [Modify Product](actions/modify-product.md) | update | Updates an existing product in Fatture in Cloud. |

### Vendors

| Action | Operation | Description |
| --- | --- | --- |
| [Create Supplier](actions/create-supplier.md) | create | Creates a new supplier in Fatture in Cloud. |
| [Delete Supplier](actions/delete-supplier.md) | delete | Deletes an existing supplier from Fatture in Cloud. |
| [Get Supplier](actions/get-supplier.md) | read | Retrieves a supplier from Fatture in Cloud. |
| [List Suppliers](actions/list-suppliers.md) | read | Retrieves suppliers from Fatture in Cloud. |
| [Modify Supplier](actions/modify-supplier.md) | update | Updates an existing supplier in Fatture in Cloud. |

