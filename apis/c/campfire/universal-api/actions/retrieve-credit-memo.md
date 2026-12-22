# Campfire: Retrieve Credit Memo

Retrieves a credit memo from Campfire.

```
POST https://connect.mindcloud.co/v2/universal/apps/campfire/actions/retrieve-credit-memo/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Campfire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/campfire/actions/retrieve-credit-memo/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/campfire/actions/retrieve-credit-memo/run', {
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
| `id` | number | yes | The credit memo ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount_remaining": 1,
      "amount_used": 1,
      "application_status": "string",
      "applied_date": "2026-05-07T12:00:00.000Z",
      "attachments": [
        {}
      ],
      "client": 1,
      "client_email": "ava@example.com",
      "client_name": "Ava Chen",
      "contract": 1,
      "contract_name": "Ava Chen",
      "created_at": "2026-05-07T12:00:00.000Z",
      "credit_account": 1,
      "credit_account_name": "Ava Chen",
      "credit_account_number": "string",
      "credit_memo_date": "2026-05-07T12:00:00.000Z",
      "credit_memo_number": "string",
      "currency": "string",
      "customer": 1,
      "deleted_at": "2026-05-07T12:00:00.000Z",
      "entity": 1,
      "entity_currency": "string",
      "entity_name": "Ava Chen",
      "exchange_rate": 1,
      "id": 1,
      "is_deleted": true,
      "journal_entry": 1,
      "last_modified_at": "2026-05-07T12:00:00.000Z",
      "last_sent_at": "2026-05-07T12:00:00.000Z",
      "lines": [
        {}
      ],
      "message_on_credit_memo": "string",
      "payments": [
        {}
      ],
      "ref_number": "string",
      "total_amount": 1,
      "voided_date": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount_remaining` | number |  |
| `amount_used` | number |  |
| `application_status` | string |  |
| `applied_date` | date |  |
| `attachments` | array<object> |  |
| `client` | number |  |
| `client_email` | string |  |
| `client_name` | string |  |
| `contract` | number |  |
| `contract_name` | string |  |
| `created_at` | date |  |
| `credit_account` | number |  |
| `credit_account_name` | string |  |
| `credit_account_number` | string |  |
| `credit_memo_date` | date |  |
| `credit_memo_number` | string |  |
| `currency` | string |  |
| `customer` | number |  |
| `deleted_at` | date |  |
| `entity` | number |  |
| `entity_currency` | string |  |
| `entity_name` | string |  |
| `exchange_rate` | number |  |
| `id` | number |  |
| `is_deleted` | boolean |  |
| `journal_entry` | number |  |
| `last_modified_at` | date |  |
| `last_sent_at` | date |  |
| `lines` | array<object> |  |
| `message_on_credit_memo` | string |  |
| `payments` | array<object> |  |
| `ref_number` | string |  |
| `total_amount` | number |  |
| `voided_date` | date |  |

## Native endpoint

Through the native Campfire API, this operation is `GET /coa/api/v1/credit-memo/:id` (base URL `https://api.meetcampfire.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-credit-memo.md) for the provider-specific parameters and requirements.

