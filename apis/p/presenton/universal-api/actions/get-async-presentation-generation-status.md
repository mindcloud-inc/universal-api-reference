# Presenton: Get Async Presentation Generation Status



```
POST https://connect.mindcloud.co/v2/universal/apps/presenton/actions/get-async-presentation-generation-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Presenton `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/presenton/actions/get-async-presentation-generation-status/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/presenton/actions/get-async-presentation-generation-status/run', {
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
| `id` | string | yes | The async task ID to check. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "data": {
        "creditsConsumed": 1,
        "editPath": "string",
        "path": "string",
        "presentationId": "string"
      },
      "id": "string",
      "message": "string",
      "status": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `data.creditsConsumed` | number |  |
| `data.editPath` | string |  |
| `data.path` | string |  |
| `data.presentationId` | string |  |
| `id` | string |  |
| `message` | string |  |
| `status` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Presenton API, this operation is `GET /api/v1/ppt/presentation/status/:id` (base URL `https://api.presenton.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-async-presentation-generation-status.md) for the provider-specific parameters and requirements.

