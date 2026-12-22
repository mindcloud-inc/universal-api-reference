# <img src="https://images.mindcloud.co/apps/icons/sf-logo_1774370260627.png" alt="Salesforce logo" width="28" height="28"> Salesforce: Universal API

Salesforce through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/salesForce/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Contacts](actions/get-contacts.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesForce/actions/get-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create |  |
| [Get Contact by Email](actions/get-contact-by-email.md) | read |  |
| [Get Contacts](actions/get-contacts.md) | read |  |

### Credit Memos

| Action | Operation | Description |
| --- | --- | --- |
| [List Credit Memos](actions/list-credit-memos.md) | read |  |

### Credit Notes

| Action | Operation | Description |
| --- | --- | --- |
| [List Billing Credit Notes](actions/list-billing-credit-notes.md) | read |  |

### CRM Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [Create Account](actions/create-account.md) | create |  |

### Fulfillments

| Action | Operation | Description |
| --- | --- | --- |
| [Get Fulfillment Orders](actions/get-fulfillment-orders.md) | read |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [List Billing Invoices](actions/list-billing-invoices.md) | read |  |
| [List Invoices](actions/list-invoices.md) | read |  |

### Order Delivery Group

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Delivery Group](actions/get-order-delivery-group.md) | read |  |

### Order Delivery Method

| Action | Operation | Description |
| --- | --- | --- |
| [Get Order Delivery Method](actions/get-order-delivery-method.md) | read |  |

### Price Books

| Action | Operation | Description |
| --- | --- | --- |
| [List Pricebook](actions/list-pricebook.md) | read |  |

### Pricebook Entry

| Action | Operation | Description |
| --- | --- | --- |
| [List Pricebook Entry](actions/list-pricebook-entry.md) | read |  |

### Products

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create |  |
| [Find Product Offer by Product Code](actions/find-product-by-product-code.md) | read |  |
| [Update Product](actions/update-product.md) | update |  |

### Quote Lines

| Action | Operation | Description |
| --- | --- | --- |
| [Get Deleted Quote Line Items](actions/get-deleted-quote-line-items.md) | read |  |
| [List Quote Line Items](actions/list-quote-line-items.md) | read |  |

### Quotes

| Action | Operation | Description |
| --- | --- | --- |
| [List Quotes](actions/list-quotes.md) | read |  |

### Record

| Action | Operation | Description |
| --- | --- | --- |
| [Create Record](actions/create-record.md) | create |  |
| [Delete Record](actions/delete-record.md) | delete |  |
| [Update Record](actions/update-recordv2.md) | update |  |

### Sales Order Lines

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order Item](actions/create-order-item.md) | create |  |
| [Update Order Items](actions/update-invoice.md) | update |  |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create |  |
| [Find Order by OrderNumber](actions/get-order.md) | read | Get the ID for a single Order object by its Order Number |
| [List Orders](actions/list-orders.md) | read |  |

### Sobject

| Action | Operation | Description |
| --- | --- | --- |
| [Org sObjects (Lookup)](actions/lookup-s-objects.md) | read | Returns the authenticated organizations sObjects for Lookup fields. |

### Soql Query

| Action | Operation | Description |
| --- | --- | --- |
| [Query (SOQL)](actions/query.md) | read | Use raw SOQL syntax to Query your Salesforce Org. |
| [Query Order Items (test)](actions/query-order-items-test.md) | read |  |

