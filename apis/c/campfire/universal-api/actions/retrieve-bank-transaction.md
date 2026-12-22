# Campfire: Retrieve Bank Transaction

Retrieves a bank transaction from Campfire.

```
POST https://connect.mindcloud.co/v2/universal/apps/campfire/actions/retrieve-bank-transaction/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Campfire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/campfire/actions/retrieve-bank-transaction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/campfire/actions/retrieve-bank-transaction/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The bank transaction ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "account": 1,
      "account_name": "Ava Chen",
      "amount": 1,
      "amount_native": 1,
      "assigned": true,
      "bank_description": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "customer": 1,
      "date_month": "string",
      "date_year": "string",
      "deleted_at": "2026-05-07T12:00:00.000Z",
      "excluded": true,
      "id": 1,
      "is_deleted": true,
      "journal": 1,
      "journal_order": "string",
      "kind": "string",
      "last_modified_at": "2026-05-07T12:00:00.000Z",
      "merchant_name": "Ava Chen",
      "note": "string",
      "posted_at": "2026-05-07T12:00:00.000Z",
      "reconciliation_report": 1,
      "reconciliation_report_ending_date": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "transaction_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account` | number |  |
| `account_name` | string |  |
| `amount` | number |  |
| `amount_native` | number |  |
| `assigned` | boolean |  |
| `bank_description` | string |  |
| `created_at` | date |  |
| `currency` | string |  |
| `customer` | number |  |
| `date_month` | string |  |
| `date_year` | string |  |
| `deleted_at` | date |  |
| `excluded` | boolean |  |
| `id` | number |  |
| `is_deleted` | boolean |  |
| `journal` | number |  |
| `journal_order` | string |  |
| `kind` | string |  |
| `last_modified_at` | date |  |
| `merchant_name` | string |  |
| `note` | string |  |
| `posted_at` | date |  |
| `reconciliation_report` | number |  |
| `reconciliation_report_ending_date` | date |  |
| `status` | string |  |
| `transaction_id` | string |  |

## Native endpoint

Through the native Campfire API, this operation is `GET /ca/api/transaction/:id` (base URL `https://api.meetcampfire.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-bank-transaction.md) for the provider-specific parameters and requirements.

