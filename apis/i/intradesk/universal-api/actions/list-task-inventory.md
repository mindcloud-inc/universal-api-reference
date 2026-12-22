# Intradesk: List Task Inventory

Retrieves task inventory from Intradesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/intradesk/actions/list-task-inventory/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Intradesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intradesk/actions/list-task-inventory/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intradesk/actions/list-task-inventory/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskId` | string | yes | Task identifier from Intradesk TaskForm API path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdBy": "string",
      "customerId": 1,
      "date": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "isArchived": true,
      "measureUnit": "string",
      "taskId": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "updatedBy": "string",
      "userId": 1,
      "userName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `createdBy` | string |  |
| `customerId` | number |  |
| `date` | date |  |
| `id` | number |  |
| `isArchived` | boolean |  |
| `measureUnit` | string |  |
| `taskId` | number |  |
| `updatedAt` | date |  |
| `updatedBy` | string |  |
| `userId` | number |  |
| `userName` | string |  |

## Native endpoint

Through the native Intradesk API, this operation is `GET /taskform/api/TaskInventory/{taskId}` (base URL `https://apigw.intradesk.ru`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-task-inventory.md) for the provider-specific parameters and requirements.

