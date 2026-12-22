# <img src="https://images.mindcloud.co/apps/icons/781d2f73faf9be2779ba6c641fbbb782_1775166078167.png" alt="Zoho Books logo" width="28" height="28"> Zoho Books: Universal API

Manage invoices, expenses, taxes, reconciliation, and financial reports

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zohoBooks/latest
- **Category:** Commerce / Accounting
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.zoho.com/books/
- **Vendor API docs:** https://www.zoho.com/books/api/v3/introduction/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Organizations](actions/list-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoBooks/actions/list-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Bill

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bill](actions/create-bill.md) | create |  |
| [Get Bill](actions/get-bill.md) | read |  |
| [List Bills](actions/list-bills.md) | read |  |
| [Update Bill](actions/update-bill.md) | update |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Create Contact](actions/create-contact.md) | create |  |
| [Get Contact](actions/get-contact.md) | read |  |
| [List Contacts](actions/list-contacts.md) | read |  |
| [Update Contact](actions/update-contact.md) | update |  |

### Customer Payment

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer Payment](actions/create-customer-payment.md) | create |  |
| [List Customer Payments](actions/list-customer-payments.md) | read |  |
| [Retrieve Customer Payment](actions/retrieve-customer-payment.md) | read |  |
| [Update Customer Payment](actions/update-customer-payment.md) | update |  |

### Estimate

| Action | Operation | Description |
| --- | --- | --- |
| [Create Estimate](actions/create-estimate.md) | create |  |
| [Get Estimate](actions/get-estimate.md) | read |  |
| [List Estimates](actions/list-estimates.md) | read |  |
| [Update Estimate](actions/update-estimate.md) | update |  |

### Invoice

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create |  |
| [Get Invoice](actions/get-invoice.md) | read |  |
| [List Invoices](actions/list-invoices.md) | read |  |
| [Update Invoice](actions/update-invoice.md) | update |  |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item](actions/create-item.md) | create |  |
| [Get Item](actions/get-item.md) | read |  |
| [List Items](actions/list-items.md) | read |  |
| [Update Item](actions/update-item.md) | update |  |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List Organizations](actions/list-organizations.md) | read |  |

