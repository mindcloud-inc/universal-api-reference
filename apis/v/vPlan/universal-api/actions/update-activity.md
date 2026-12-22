# vPlan: Update Activity

Updates an existing activity in vPlan.

```
POST https://connect.mindcloud.co/v2/universal/apps/vPlan/actions/update-activity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a vPlan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vPlan/actions/update-activity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "description": "Updated through MindCloud validation",
    "id": "23f65533-c326-481e-a15d-9b18f2a08ce6"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vPlan/actions/update-activity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "description": "Updated through MindCloud validation",
      "id": "23f65533-c326-481e-a15d-9b18f2a08ce6"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `description` | string | yes | Activity description. Default: `Updated through MindCloud validation`. |
| `id` | string | yes | Activity identifier. Default: `23f65533-c326-481e-a15d-9b18f2a08ce6`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived_at": "string",
      "billable": true,
      "code": "string",
      "created_at": "string",
      "day_max_duration": 1,
      "default_duration": 1,
      "deleted_at": "string",
      "description": "string",
      "external_ref": "string",
      "hourly_rate": 1,
      "id": "string",
      "item_id": "string",
      "resource_type": "string",
      "transaction": "string",
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived_at` | string | Archive timestamp. |
| `billable` | boolean | Whether the activity is billable. |
| `code` | string | Activity code. |
| `created_at` | string | Creation timestamp. |
| `day_max_duration` | number | Maximum day duration. |
| `default_duration` | number | Default duration. |
| `deleted_at` | string | Deletion timestamp. |
| `description` | string | Activity description. |
| `external_ref` | string | External reference. |
| `hourly_rate` | number | Hourly rate. |
| `id` | string | Activity identifier. |
| `item_id` | string | Linked item identifier when present. |
| `resource_type` | string | Activity resource type. |
| `transaction` | string | Provider transaction value. |
| `updated_at` | string | Last update timestamp. |

## Native endpoint

Through the native vPlan API, this operation is `PUT /activity/[:id]` (base URL `https://api.vplan.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-activity.md) for the provider-specific parameters and requirements.

