# 88stacks Image Generator: Update Model

Updates an existing image generation model in 88stacks Image Generator.

```
POST https://connect.mindcloud.co/v2/universal/apps/stacksImageGenerator/actions/update-model/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 88stacks Image Generator `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stacksImageGenerator/actions/update-model/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stacksImageGenerator/actions/update-model/run', {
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
| `id` | string | yes | ID of the model to update. |
| `name` | string | no | New name for the model. |
| `callback` | string | no | Webhook URL to call for model updates. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "callback": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "instancePrompt": "string",
      "invokesCount": 1,
      "keyword": "string",
      "name": "Ava Chen",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `callback` | string |  |
| `createdAt` | date |  |
| `id` | string |  |
| `instancePrompt` | string |  |
| `invokesCount` | number |  |
| `keyword` | string |  |
| `name` | string |  |
| `status` | string |  |

## Native endpoint

Through the native 88stacks Image Generator API, this operation is `PATCH /api/v1/models/:id` (base URL `https://api.88stacks.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-model.md) for the provider-specific parameters and requirements.

