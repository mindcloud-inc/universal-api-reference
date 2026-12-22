# Cohere: Chat

Generates a chat response in Cohere.

```
POST https://connect.mindcloud.co/v2/universal/apps/cohere/actions/chat/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cohere `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cohere/actions/chat/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cohere/actions/chat/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "chatHistory": [
        {}
      ],
      "citations": [
        {}
      ],
      "documents": [
        {}
      ],
      "finishReason": "string",
      "generationId": "string",
      "meta": {},
      "responseId": "string",
      "searchQueries": [
        {}
      ],
      "searchResults": [
        {}
      ],
      "text": "string",
      "toolCalls": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `chatHistory` | array<object> |  |
| `citations` | array<object> |  |
| `documents` | array<object> |  |
| `finishReason` | string |  |
| `generationId` | string |  |
| `meta` | object |  |
| `responseId` | string |  |
| `searchQueries` | array<object> |  |
| `searchResults` | array<object> |  |
| `text` | string |  |
| `toolCalls` | array<object> |  |

## Native endpoint

Through the native Cohere API, this operation is `POST /v1/chat` (base URL `https://api.cohere.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/chat.md) for the provider-specific parameters and requirements.

