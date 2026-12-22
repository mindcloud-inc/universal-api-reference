# Browse AI: Get Robot

Retrieves a robot from Browse AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/browseAI/actions/get-robot/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Browse AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/browseAI/actions/get-robot/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "robotId": "c3689adb-50aa-44af-b265-a7e0d4e5846e"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/browseAI/actions/get-robot/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "robotId": "c3689adb-50aa-44af-b265-a7e0d4e5846e"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `robotId` | string | yes | Unique robot ID You can find a robot's ID by opening it on the dashboard and copying its ID in the browser address bar. Example: `c3689adb-50aa-44af-b265-a7e0d4e5846e`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": 1,
      "id": "string",
      "inputParameters": [
        {}
      ],
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | number | Robot creation date and time in the form of a Unix timestamp |
| `id` | string | Unique robot ID |
| `inputParameters` | array<object> |  |
| `name` | string | Robot name |

## Native endpoint

Through the native Browse AI API, this operation is `GET /robots/:robotId` (base URL `https://api.browse.ai/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-robot.md) for the provider-specific parameters and requirements.

