# SectorFlow.AI: Get Expert



```
POST https://connect.mindcloud.co/v2/universal/apps/sectorFlowAI/actions/get-expert/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SectorFlow.AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sectorFlowAI/actions/get-expert/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "plusId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sectorFlowAI/actions/get-expert/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "plusId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `plusId` | string | yes | The expert UUID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "context": "string",
      "created": "string",
      "description": "string",
      "files": [
        {}
      ],
      "id": "string",
      "isPublic": true,
      "title": "string",
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `context` | string |  |
| `created` | string |  |
| `description` | string |  |
| `files` | array<object> |  |
| `id` | string |  |
| `isPublic` | boolean |  |
| `title` | string |  |
| `userId` | number |  |

## Native endpoint

Through the native SectorFlow.AI API, this operation is `GET /plus/{plusId}` (base URL `https://platform.sectorflow.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-expert.md) for the provider-specific parameters and requirements.

