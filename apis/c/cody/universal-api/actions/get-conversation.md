# Cody: Get Conversation



```
POST https://connect.mindcloud.co/v2/universal/apps/cody/actions/get-conversation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cody `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cody/actions/get-conversation/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cody/actions/get-conversation/run', {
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
| `id` | string | yes | Id of the conversation. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includes` | list<string> | no | Lists document ids the conversation is focused on. One of: `document_ids`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "botId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `botId` | string | Selected bot identifier. |
| `createdAt` | date | Conversation creation timestamp. |
| `id` | string | Conversation identifier. |
| `name` | string | Conversation name. |

## Native endpoint

Through the native Cody API, this operation is `GET /conversations/:id` (base URL `https://getcody.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-conversation.md) for the provider-specific parameters and requirements.

