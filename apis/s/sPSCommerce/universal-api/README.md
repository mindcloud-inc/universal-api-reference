# <img src="https://images.mindcloud.co/apps/icons/sps-commerce-corp-2015-logo_1757365700190.png" alt="SPS Commerce logo" width="28" height="28"> SPS Commerce: Universal API

SPS Commerce through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sPSCommerce/latest
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Transaction](actions/get-transaction.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sPSCommerce/actions/get-transaction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filePath": "testout/fileName.dat"
  }
}'
```

## Actions (10)

### Invoices

| Action | Operation | Description |
| --- | --- | --- |
| [List Forms](actions/list-forms.md) | read |  |
| [List Packing Slip](actions/list-packing-slip.md) | read |  |
| [List Packing Slips](actions/list-packing-slips.md) | read |  |

### Sales Orders

| Action | Operation | Description |
| --- | --- | --- |
| [List Shipping Label by ID](actions/list-shipping-label.md) | read |  |
| [List Shipping Labels](actions/list-shipping-labels.md) | read |  |

### Transactions

| Action | Operation | Description |
| --- | --- | --- |
| [Create Transaction](actions/create-transaction.md) | create | This API accepts a payload that initiates a new transaction. |
| [Delete Transaction](actions/delete-transaction.md) | delete | Delete a specific transaction file. |
| [Get Transaction](actions/get-transaction.md) | read | Retrieve a specific file. |
| [List Transaction Histories](actions/list-transaction-histories.md) | read |  |
| [List Transactions](actions/list-transactions.md) | read | Get a list of files in a specified directory. |

