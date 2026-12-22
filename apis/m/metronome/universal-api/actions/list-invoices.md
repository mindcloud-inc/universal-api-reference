# Metronome: List Invoices

Retrieves invoices from Metronome.

```
POST https://connect.mindcloud.co/v2/universal/apps/metronome/actions/list-invoices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Metronome `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/metronome/actions/list-invoices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/metronome/actions/list-invoices/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billable_status": "string",
      "contract_id": "string",
      "credit_type": {
        "id": "string",
        "name": "Ava Chen"
      },
      "customer_id": "string",
      "end_timestamp": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "issued_at": "2026-05-07T12:00:00.000Z",
      "line_items": [
        {
          "credit_type": {
            "id": "string",
            "name": "Ava Chen"
          },
          "ending_before": "2026-05-07T12:00:00.000Z",
          "is_prorated": true,
          "name": "Ava Chen",
          "product_id": "string",
          "product_type": "string",
          "quantity": 1,
          "starting_at": "2026-05-07T12:00:00.000Z",
          "subscription_id": "string",
          "total": 1,
          "type": "string",
          "unit_price": 1
        }
      ],
      "start_timestamp": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "total": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billable_status` | string |  |
| `contract_id` | string |  |
| `credit_type.id` | string |  |
| `credit_type.name` | string |  |
| `customer_id` | string |  |
| `end_timestamp` | date |  |
| `id` | string |  |
| `issued_at` | date |  |
| `line_items[].credit_type.id` | string |  |
| `line_items[].credit_type.name` | string |  |
| `line_items[].ending_before` | date |  |
| `line_items[].is_prorated` | boolean |  |
| `line_items[].name` | string |  |
| `line_items[].product_id` | string |  |
| `line_items[].product_type` | string |  |
| `line_items[].quantity` | number |  |
| `line_items[].starting_at` | date |  |
| `line_items[].subscription_id` | string |  |
| `line_items[].total` | number |  |
| `line_items[].type` | string |  |
| `line_items[].unit_price` | number |  |
| `start_timestamp` | date |  |
| `status` | string |  |
| `total` | number |  |
| `type` | string |  |

## Native endpoint

Through the native Metronome API, this operation is `GET /v1/customers/:customer_id/invoices` (base URL `https://api.metronome.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-invoices.md) for the provider-specific parameters and requirements.

