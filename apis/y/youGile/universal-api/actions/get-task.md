# YouGile: Get task

Retrieves details for a task from YouGile.

```
POST https://connect.mindcloud.co/v2/universal/apps/youGile/actions/get-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a YouGile `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/youGile/actions/get-task/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/youGile/actions/get-task/run', {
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
| `id` | string | yes | The YouGile task ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "columnId": "string",
      "completed": true,
      "createdBy": "string",
      "deadline": {},
      "deleted": true,
      "description": "string",
      "id": "string",
      "idTaskCommon": "string",
      "idTaskProject": "string",
      "stickers": {},
      "timestamp": 1,
      "title": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `columnId` | string |  |
| `completed` | boolean |  |
| `createdBy` | string |  |
| `deadline` | object |  |
| `deleted` | boolean |  |
| `description` | string |  |
| `id` | string |  |
| `idTaskCommon` | string |  |
| `idTaskProject` | string |  |
| `stickers` | object |  |
| `timestamp` | number |  |
| `title` | string |  |
| `type` | string |  |

## Native endpoint

Through the native YouGile API, this operation is `GET /tasks/:id` (base URL `{{credentials.companyDomain}}/api-v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-task.md) for the provider-specific parameters and requirements.

