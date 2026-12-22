# <img src="https://images.mindcloud.co/apps/icons/billcom-icon_1782392943243.png" alt="BILL Payables & Receivables logo" width="28" height="28"> BILL Payables & Receivables: Universal API

The intelligent way to create and pay bills, send invoices, manage expenses, control budgets, and access the credit your business needs to grow—all on one platform.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/billcom/latest
- **Category:** Commerce / Payments & Billing
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.bill.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billcom/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (19)

### Bill Approver

| Action | Operation | Description |
| --- | --- | --- |
| [List Approvers Assigned to a Bill](actions/list-bill-approvers.md) | read | Retrieves approvers assigned to a bill in Bill.com. |

### Bill Credit

| Action | Operation | Description |
| --- | --- | --- |
| [List Bill Credits](actions/list-bill-credits.md) | read | Retrieves bill credits from Bill.com. |

### Bills

| Action | Operation | Description |
| --- | --- | --- |
| [Get Bill](actions/get-bill.md) | read | Retrieves a bill from Bill.com. |
| [List Bills](actions/list-bills.md) | read | Retrieves bills from Bill.com. |

### Chart Of Accounts

| Action | Operation | Description |
| --- | --- | --- |
| [List Charts of Accounts](actions/list-charts-of-accounts.md) | read | Retrieves chart of accounts from Bill.com. |

### Customers

| Action | Operation | Description |
| --- | --- | --- |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Bill.com. |

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [List Invoices](actions/list-invoices.md) | read | Retrieves invoices from Bill.com. |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [List Items](actions/list-items.md) | read | Retrieves items from Bill.com. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Approve Bill](actions/approve-bill.md) | create | Approves a bill in Bill.com. |
| [Authenticate](actions/authenticate.md) | create | Signs in to Bill.com and creates an API session. |
| [Create Record](actions/create-record.md) | create | Creates a record in Bill.com. |
| [Update Record](actions/create-record-copy.md) | update | Updates a record in Bill.com. |

### Purchase Orders

| Action | Operation | Description |
| --- | --- | --- |
| [List Purchase Orders](actions/list-purchase-orders.md) | read | Retrieves purchase orders from Bill.com. |

### Sent Payment

| Action | Operation | Description |
| --- | --- | --- |
| [List Sent Payments](actions/list-sent-payments.md) | read | Retrieves sent payments from Bill.com. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from Bill.com. |

### Vendor Credits

| Action | Operation | Description |
| --- | --- | --- |
| [List Vendor Credits](actions/list-vendor-credits.md) | read | Retrieves vendor credits from Bill.com. |

### Vendors

| Action | Operation | Description |
| --- | --- | --- |
| [Create Vendor](actions/create-vendor.md) | create | Creates a vendor in Bill.com. |
| [List Vendors](actions/list-vendors.md) | read | Retrieves vendors from Bill.com. |
| [Update Vendor](actions/update-vendor.md) | update | Updates a vendor in Bill.com. |

