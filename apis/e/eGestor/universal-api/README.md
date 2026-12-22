# <img src="https://images.mindcloud.co/apps/icons/e-gestor_1775060627483.png" alt="eGestor logo" width="28" height="28"> eGestor: Universal API

Manage eGestor sales, purchases, inventory, finance, and invoices

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/eGestor/latest
- **Category:** Commerce / ERP
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://egestor.com.br/
- **Vendor API docs:** https://egestor.docs.apiary.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Pix Status](actions/check-pix-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eGestor/actions/check-pix-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "codigo": "1"
  }
}'
```

## Actions (40)

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read | Retrieves company details from eGestor. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a new contact in eGestor. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes an existing contact from eGestor. |
| [Get Contact](actions/get-contact.md) | read | Retrieves details for a contact from eGestor. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves a list of contacts from eGestor. |
| [Update Contact](actions/update-contact.md) | update | Updates an existing contact in eGestor. |

### Payable

| Action | Operation | Description |
| --- | --- | --- |
| [Create Payable](actions/create-payable.md) | create | Creates a new payable in eGestor. |
| [Get Payable](actions/get-payable.md) | read | Retrieves details for a payable from eGestor. |
| [List Payables](actions/list-payables.md) | read | Retrieves a list of payables from eGestor. |
| [Pay Payable](actions/pay-payable.md) | update | Marks a payable as paid in eGestor. |
| [Update Payable](actions/update-payable.md) | update | Updates an existing payable in eGestor. |

### Pix Charge

| Action | Operation | Description |
| --- | --- | --- |
| [Check Pix Status](actions/check-pix-status.md) | read | Retrieves the status of a Pix charge from eGestor. |
| [Create Pix Charge](actions/create-pix-charge.md) | create | Creates a new Pix charge in eGestor. |
| [Get Pix Charge](actions/get-pix-charge.md) | read | Retrieves details for a Pix charge from eGestor. |
| [List Pix Charges](actions/list-pix-charges.md) | read | Retrieves a list of Pix charges from eGestor. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in eGestor. |
| [Delete Product](actions/delete-product.md) | delete | Deletes an existing product from eGestor. |
| [Get Product](actions/get-product.md) | read | Retrieves details for a product from eGestor. |
| [List Products](actions/list-products.md) | read | Retrieves a list of products from eGestor. |
| [Update Product](actions/update-product.md) | update | Updates an existing product in eGestor. |

### Purchase

| Action | Operation | Description |
| --- | --- | --- |
| [Create Purchase](actions/create-purchase.md) | create | Creates a new purchase in eGestor. |
| [Finalize Purchase](actions/finalize-purchase.md) | update | Finalizes a purchase in eGestor. |
| [Get Purchase](actions/get-purchase.md) | read | Retrieves details for a purchase from eGestor. |
| [List Purchases](actions/list-purchases.md) | read | Retrieves a list of purchases from eGestor. |
| [Reopen Purchase](actions/reopen-purchase.md) | update | Reopens a purchase in eGestor. |

### Receivable

| Action | Operation | Description |
| --- | --- | --- |
| [Create Receivable](actions/create-receivable.md) | create | Creates a new receivable in eGestor. |
| [Get Receivable](actions/get-receivable.md) | read | Retrieves details for a receivable from eGestor. |
| [List Receivables](actions/list-receivables.md) | read | Retrieves a list of receivables from eGestor. |
| [Receive Receivable](actions/receive-receivable.md) | update | Marks a receivable as received in eGestor. |
| [Update Receivable](actions/update-receivable.md) | update | Updates an existing receivable in eGestor. |

### Sale

| Action | Operation | Description |
| --- | --- | --- |
| [Create Sale](actions/create-sale.md) | create | Creates a new sale in eGestor. |
| [Generate Sale NFe](actions/generate-sale-n-fe.md) | update | Generates an NFe for a sale in eGestor. |
| [Get Sale](actions/get-sale.md) | read | Retrieves details for a sale from eGestor. |
| [List Sales](actions/list-sales.md) | read | Retrieves a list of sales from eGestor. |
| [Update Sale](actions/update-sale.md) | update | Updates an existing sale in eGestor. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [Create Service](actions/create-service.md) | create | Creates a new service in eGestor. |
| [Delete Service](actions/delete-service.md) | delete | Deletes an existing service from eGestor. |
| [Get Service](actions/get-service.md) | read | Retrieves details for a service from eGestor. |
| [List Services](actions/list-services.md) | read | Retrieves a list of services from eGestor. |
| [Update Service](actions/update-service.md) | update | Updates an existing service in eGestor. |

