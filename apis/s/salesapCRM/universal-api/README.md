# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-04-17-as-17_1776457183785.png" alt="SalesapCRM logo" width="28" height="28"> SalesapCRM: Universal API

SalesapCRM is a CRM API for managing contacts, companies, deals, orders, tasks, events, products, invoices, and related sales operations through Salesap's JSON:API REST interface.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/salesapCRM/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://salesap.ru/
- **Vendor API docs:** https://api.salesap.ru/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current Token](actions/get-current-token.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesapCRM/actions/get-current-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (40)

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Create Company](actions/create-company.md) | create | Creates a company in SalesapCRM. |
| [Delete Company](actions/delete-company.md) | delete | Deletes a company from SalesapCRM. |
| [Get Company](actions/get-company.md) | read | Retrieves a company from SalesapCRM. |
| [List Companies](actions/list-companies.md) | read | Retrieves companies from SalesapCRM. |
| [Update Company](actions/update-company.md) | update | Updates a company in SalesapCRM. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create | Creates a contact in SalesapCRM. |
| [Delete Contact](actions/delete-contact.md) | delete | Deletes a contact from SalesapCRM. |
| [Get Contact](actions/get-contact.md) | read | Retrieves a contact from SalesapCRM. |
| [List Contacts](actions/list-contacts.md) | read | Retrieves contacts from SalesapCRM. |
| [Update Contact](actions/update-contact.md) | update | Updates a contact in SalesapCRM. |

### Current Token

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current Token](actions/get-current-token.md) | read | Retrieves the current token details from SalesapCRM. |

### Deal

| Action | Operation | Description |
| --- | --- | --- |
| [Create Deal](actions/create-deal.md) | create | Creates a deal in SalesapCRM. |
| [Delete Deal](actions/delete-deal.md) | delete | Deletes a deal from SalesapCRM. |
| [Get Deal](actions/get-deal.md) | read | Retrieves a deal from SalesapCRM. |
| [List Deals](actions/list-deals.md) | read | Retrieves deals from SalesapCRM. |
| [Update Deal](actions/update-deal.md) | update | Updates a deal in SalesapCRM. |

### Diary Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Diary Event](actions/create-diary-event.md) | create | Creates a diary event in SalesapCRM. |
| [Delete Diary Event](actions/delete-diary-event.md) | delete | Deletes a diary event from SalesapCRM. |
| [Get Diary Event](actions/get-diary-event.md) | read | Retrieves a diary event from SalesapCRM. |
| [List Diary Events](actions/list-diary-events.md) | read | Retrieves diary events from SalesapCRM. |
| [Update Diary Event](actions/update-diary-event.md) | update | Updates a diary event in SalesapCRM. |

### Diary Task

| Action | Operation | Description |
| --- | --- | --- |
| [Create Diary Task](actions/create-diary-task.md) | create | Creates a diary task in SalesapCRM. |
| [Delete Diary Task](actions/delete-diary-task.md) | delete | Deletes a diary task from SalesapCRM. |
| [Get Diary Task](actions/get-diary-task.md) | read | Retrieves a diary task from SalesapCRM. |
| [List Diary Tasks](actions/list-diary-tasks.md) | read | Retrieves diary tasks from SalesapCRM. |
| [Update Diary Task](actions/update-diary-task.md) | update | Updates a diary task in SalesapCRM. |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create | Creates an invoice in SalesapCRM. |
| [Get Invoice](actions/get-invoice.md) | read | Retrieves an invoice from SalesapCRM. |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from SalesapCRM. |
| [Update Invoice](actions/update-invoice.md) | update | Updates an invoice in SalesapCRM. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates an order in SalesapCRM. |
| [Delete Order](actions/delete-order.md) | delete | Deletes an order from SalesapCRM. |
| [Get Order](actions/get-order.md) | read | Retrieves an order from SalesapCRM. |
| [List Orders](actions/list-orders.md) | read | Retrieves orders from SalesapCRM. |
| [Update Order](actions/update-order.md) | update | Updates an order in SalesapCRM. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a product in SalesapCRM. |
| [Delete Product](actions/delete-product.md) | delete | Deletes a product from SalesapCRM. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from SalesapCRM. |
| [List Products](actions/list-products.md) | read | Retrieves products from SalesapCRM. |
| [Update Product](actions/update-product.md) | update | Updates a product in SalesapCRM. |

