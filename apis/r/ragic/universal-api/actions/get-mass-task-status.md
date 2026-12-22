# Ragic: Get Mass Task Status

Retrieves mass task status from Ragic.

```
POST https://connect.mindcloud.co/v2/universal/apps/ragic/actions/get-mass-task-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ragic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ragic/actions/get-mass-task-status/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ragic/actions/get-mass-task-status/run', {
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
| `taskId` | string | yes | UUID returned by a Ragic mass operation. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ap": "string",
      "id": "string",
      "message": "string",
      "processed": 1,
      "status": "string",
      "taskName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ap` | string | Ragic application path that owns the task. |
| `id` | string | Mass-operation task identifier. |
| `message` | string | Ragic status message for the task. |
| `processed` | number | Number of processed records when provided by Ragic. |
| `status` | string | Current asynchronous task status. |
| `taskName` | string | Mass-operation task name. |

## Native endpoint

Through the native Ragic API, this operation is `GET /` (base URL `{{credentials.serverUrl}}/mindcloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-mass-task-status.md) for the provider-specific parameters and requirements.

