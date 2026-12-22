# PiAPI/NanoBanana: List User Task History



```
POST https://connect.mindcloud.co/v2/universal/apps/piAPINanoBanana/actions/list-user-task-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PiAPI/NanoBanana `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPINanoBanana/actions/list-user-task-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piAPINanoBanana/actions/list-user-task-history/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no |  |
| `pageSize` | number | no |  |
| `model` | string | no |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startTime` | number | no |  |
| `endTime` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "data": {
        "data": [
          {
            "action": "string",
            "detail": {
              "model": "string"
            },
            "id": 1,
            "status": "string",
            "task_id": "string",
            "task_model": "string",
            "usage": 1
          }
        ],
        "page": 1,
        "size": 1,
        "total": 1
      },
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number |  |
| `data.data[].action` | string |  |
| `data.data[].detail.model` | string |  |
| `data.data[].id` | number |  |
| `data.data[].status` | string |  |
| `data.data[].task_id` | string |  |
| `data.data[].task_model` | string |  |
| `data.data[].usage` | number |  |
| `data.page` | number |  |
| `data.size` | number |  |
| `data.total` | number |  |
| `message` | string |  |

## Native endpoint

Through the native PiAPI/NanoBanana API, this operation is `GET /api/open/tasks/histories` (base URL `https://api.piapi.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-user-task-history.md) for the provider-specific parameters and requirements.

