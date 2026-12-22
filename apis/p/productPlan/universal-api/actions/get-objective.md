# ProductPlan: Get Objective

Retrieves an objective from ProductPlan.

```
POST https://connect.mindcloud.co/v2/universal/apps/productPlan/actions/get-objective/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProductPlan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productPlan/actions/get-objective/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/productPlan/actions/get-objective/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bar_ids": [
        1
      ],
      "created_at": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "end_date": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "key_result_ids": [
        1
      ],
      "location_status": "string",
      "name": "Ava Chen",
      "opportunity_ids": [
        1
      ],
      "risk_status": "string",
      "start_date": "2026-05-07T12:00:00.000Z",
      "subject": "string",
      "team_ids": [
        1
      ],
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bar_ids` | array<number> |  |
| `created_at` | date |  |
| `description` | string |  |
| `end_date` | date |  |
| `id` | number |  |
| `key_result_ids` | array<number> |  |
| `location_status` | string |  |
| `name` | string |  |
| `opportunity_ids` | array<number> |  |
| `risk_status` | string |  |
| `start_date` | date |  |
| `subject` | string |  |
| `team_ids` | array<number> |  |
| `updated_at` | date |  |

## Native endpoint

Through the native ProductPlan API, this operation is `GET /strategy/objectives/:id` (base URL `https://app.productplan.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-objective.md) for the provider-specific parameters and requirements.

