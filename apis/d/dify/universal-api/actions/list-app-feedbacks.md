# Dify: List App Feedbacks

Retrieves app feedback entries from Dify.

```
POST https://connect.mindcloud.co/v2/universal/apps/dify/actions/list-app-feedbacks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dify/actions/list-app-feedbacks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dify/actions/list-app-feedbacks/run', {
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
| `page` | number | no | Page number to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appId": "string",
      "content": "string",
      "conversationId": "string",
      "createdAt": "string",
      "fromAccountId": "string",
      "fromEndUserId": "string",
      "fromSource": "string",
      "id": "string",
      "messageId": "string",
      "rating": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appId` | string |  |
| `content` | string |  |
| `conversationId` | string |  |
| `createdAt` | string |  |
| `fromAccountId` | string |  |
| `fromEndUserId` | string |  |
| `fromSource` | string |  |
| `id` | string |  |
| `messageId` | string |  |
| `rating` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Dify API, this operation is `GET /app/feedbacks` (base URL `https://api.dify.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-app-feedbacks.md) for the provider-specific parameters and requirements.

