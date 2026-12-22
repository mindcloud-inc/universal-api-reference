# Campfire: Retrieve Journal Entry

Retrieves a journal entry from Campfire.

```
POST https://connect.mindcloud.co/v2/universal/apps/campfire/actions/retrieve-journal-entry/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Campfire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/campfire/actions/retrieve-journal-entry/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/campfire/actions/retrieve-journal-entry/run', {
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
| `id` | number | yes | The journal entry ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attachments": [
        {}
      ],
      "bulk_upload": true,
      "created_at": "2026-05-07T12:00:00.000Z",
      "credit_memos": [
        {}
      ],
      "currency": "string",
      "customer": 1,
      "date": "2026-05-07T12:00:00.000Z",
      "debit_memos": [
        {}
      ],
      "deleted_at": "2026-05-07T12:00:00.000Z",
      "entity": 1,
      "entity_currency": "string",
      "entity_name": "Ava Chen",
      "exchange_rate": 1,
      "id": 1,
      "invoice": 1,
      "is_deleted": true,
      "journal_id": "string",
      "last_modified_at": "2026-05-07T12:00:00.000Z",
      "memo": "string",
      "order": "string",
      "ref_number": "string",
      "revenue_transactions": [
        1
      ],
      "reversal_date": "2026-05-07T12:00:00.000Z",
      "reversal_of_order": "string",
      "reversals": [
        {}
      ],
      "source": "string",
      "source_id": "string",
      "transactions": [
        {}
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attachments` | array<object> |  |
| `bulk_upload` | boolean |  |
| `created_at` | date |  |
| `credit_memos` | array<object> |  |
| `currency` | string |  |
| `customer` | number |  |
| `date` | date |  |
| `debit_memos` | array<object> |  |
| `deleted_at` | date |  |
| `entity` | number |  |
| `entity_currency` | string |  |
| `entity_name` | string |  |
| `exchange_rate` | number |  |
| `id` | number |  |
| `invoice` | number |  |
| `is_deleted` | boolean |  |
| `journal_id` | string |  |
| `last_modified_at` | date |  |
| `memo` | string |  |
| `order` | string |  |
| `ref_number` | string |  |
| `revenue_transactions` | array<number> |  |
| `reversal_date` | date |  |
| `reversal_of_order` | string |  |
| `reversals` | array<object> |  |
| `source` | string |  |
| `source_id` | string |  |
| `transactions` | array<object> |  |
| `type` | string |  |

## Native endpoint

Through the native Campfire API, this operation is `GET /coa/api/journal_entry/:id` (base URL `https://api.meetcampfire.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-journal-entry.md) for the provider-specific parameters and requirements.

