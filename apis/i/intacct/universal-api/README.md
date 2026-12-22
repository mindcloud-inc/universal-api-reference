# <img src="https://images.mindcloud.co/apps/icons/apple-touch-icon_1782233203690.png" alt="Sage Intacct logo" width="28" height="28"> Sage Intacct: Universal API

Sage Intacct through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/intacct/latest
- **Category:** Commerce / Accounting
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.sage.com/en-us/sage-business-cloud/intacct/
- **Vendor API docs:** https://developer.intacct.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check GLBATCH Duplicate](actions/check-glbatch-duplicate.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intacct/actions/check-glbatch-duplicate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Bills

| Action | Operation | Description |
| --- | --- | --- |
| [Create Bill Item](actions/createbillitem.md) | create |  |

### Budgets

| Action | Operation | Description |
| --- | --- | --- |
| [Create Budget](actions/create-budget.md) | create |  |

### Contacts

| Action | Operation | Description |
| --- | --- | --- |
| [List Contacts](actions/list-contacts.md) | read |  |

### Custom Fields

| Action | Operation | Description |
| --- | --- | --- |
| [Get Fields for Object](actions/get-fields.md) | read |  |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Create Attachment](actions/create-attachment.md) | create | Create a supporting document in a Sage Intacct attachment folder, with optional files encoded as base64. |

### General Ledger Batch

| Action | Operation | Description |
| --- | --- | --- |
| [Check GLBATCH Duplicate](actions/check-glbatch-duplicate.md) | read |  |
| [Create Journal](actions/createjournal.md) | create |  |
| [Update Journal](actions/update-journal.md) | update |  |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [Create Invoice](actions/create-invoice.md) | create |  |
| [Create Sales Invoice](actions/create-sales-invoice.md) | create |  |
| [Update Invoice](actions/update-invoice.md) | update |  |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item](actions/create-item.md) | create |  |
| [Create Item New](actions/create-item-2.md) | create |  |
| [Get Custom Object](actions/get-custom-object.md) | read |  |
| [Get Full Item](actions/get-full-item.md) | read |  |
| [Get Full Item By Name](actions/get-full-item-by-name.md) | read |  |
| [Update Item](actions/update-item.md) | update |  |

### Order Entry Transaction

| Action | Operation | Description |
| --- | --- | --- |
| [Create So Transaction](actions/create-so-transaction.md) | create |  |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order Entry Document](actions/create-order-entry-document.md) | create | Creates a new Order Entry document. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Post Raw to Stripe](actions/post-raw-to-stripe.md) | create |  |
| [Read Bank Deposits](actions/read-bank-deposits.md) | create |  |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [List Projects](actions/list-projects.md) | read |  |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Query Object](actions/query-object.md) | read |  |
| [Query Object Sum](actions/query-object-sum.md) | read |  |
| [Read By Query](actions/read-by-query.md) | read |  |

