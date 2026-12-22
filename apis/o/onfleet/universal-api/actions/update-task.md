# Onfleet: Update Task

Updates an existing task in Onfleet.

```
POST https://connect.mindcloud.co/v2/universal/apps/onfleet/actions/update-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Onfleet `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onfleet/actions/update-task/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/onfleet/actions/update-task/run', {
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
| `taskId` | string | yes | The Onfleet task ID. |
| `destination` | string | no | The ID of the updated destination. |
| `notes` | string | no | Updated notes for the task. |
| `container.type` | string | no | The container type for the updated task container. |
| `container.team` | string | no | The team ID when moving the task into a team container. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completeAfter": 1,
      "completeBefore": 1,
      "container": {},
      "destination": {},
      "id": "string",
      "notes": "string",
      "pickupTask": true,
      "quantity": 1,
      "recipients": [
        {}
      ],
      "serviceTime": 1,
      "shortId": "string",
      "state": 1,
      "trackingURL": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completeAfter` | number |  |
| `completeBefore` | number |  |
| `container` | object |  |
| `destination` | object |  |
| `id` | string |  |
| `notes` | string |  |
| `pickupTask` | boolean |  |
| `quantity` | number |  |
| `recipients` | array<object> |  |
| `serviceTime` | number |  |
| `shortId` | string |  |
| `state` | number |  |
| `trackingURL` | string |  |

## Native endpoint

Through the native Onfleet API, this operation is `PUT /tasks/:taskId` (base URL `https://onfleet.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-task.md) for the provider-specific parameters and requirements.

