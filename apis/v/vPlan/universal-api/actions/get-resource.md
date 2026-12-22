# vPlan: Get Resource

Retrieves resource details from vPlan.

```
POST https://connect.mindcloud.co/v2/universal/apps/vPlan/actions/get-resource/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a vPlan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vPlan/actions/get-resource/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "98a21931-d7ef-48de-9839-10565d5b3aab"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vPlan/actions/get-resource/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "98a21931-d7ef-48de-9839-10565d5b3aab"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Resource identifier. Default: `98a21931-d7ef-48de-9839-10565d5b3aab`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived_at": "string",
      "avatar": "string",
      "color_hex": "string",
      "created_at": "string",
      "deleted_at": "string",
      "description": "string",
      "end_date": "string",
      "external_ref": "string",
      "id": "string",
      "integration_schedule": true,
      "name": "Ava Chen",
      "start_date": "string",
      "transaction": "string",
      "type": "string",
      "updated_at": "string",
      "workdays": {},
      "workdays_start_date": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived_at` | string | Archive timestamp. |
| `avatar` | string | Avatar URL. |
| `color_hex` | string | Resource color. |
| `created_at` | string | Creation timestamp. |
| `deleted_at` | string | Deletion timestamp. |
| `description` | string | Resource description. |
| `end_date` | string | End date. |
| `external_ref` | string | External reference. |
| `id` | string | Resource identifier. |
| `integration_schedule` | boolean | Whether integration scheduling is enabled. |
| `name` | string | Resource name. |
| `start_date` | string | Start date. |
| `transaction` | string | Provider transaction value. |
| `type` | string | Resource type. |
| `updated_at` | string | Last update timestamp. |
| `workdays` | object | Configured workdays map. |
| `workdays_start_date` | string | Workday schedule start date. |

## Native endpoint

Through the native vPlan API, this operation is `GET /resource/[:id]` (base URL `https://api.vplan.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-resource.md) for the provider-specific parameters and requirements.

