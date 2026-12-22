# DenserChat: Query Chatbot

Retrieves a chatbot answer from DenserChat.

```
POST https://connect.mindcloud.co/v2/universal/apps/denserChat/actions/query-chatbot/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DenserChat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/denserChat/actions/query-chatbot/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "question": "What are the pricing options for denserbot?"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/denserChat/actions/query-chatbot/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "question": "What are the pricing options for denserbot?"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `question` | string | yes | The question to send to the Denser chatbot. Example: `What are the pricing options for denserbot?`. |
| `context[]` | array<object> | no | Prior conversation turns to send with the question. Example: `[object Object],[object Object]`. |
| `prompt` | string | no | An optional prompt override for this request. Example: `Please provide your answer in the following format: ...`. |
| `model` | list<string> | no | An optional model name for this request. One of: `claude-3-5-haiku`, `claude-3-5-sonnet`, `claude-3-7-sonnet`, `gpt-3.5`, `gpt-4`, `gpt-4o`, `gpt-4o-mini`. |
| `citation` | boolean | no | Whether to include citations in the response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "answer": "string",
      "passages": [
        {}
      ],
      "statusCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `answer` | string | The chatbot answer text. |
| `passages` | array<object> | The supporting citation passages returned by Denser. |
| `statusCode` | string | The status code reported in the Denser response body. |

## Native endpoint

Through the native DenserChat API, this operation is `POST /query` (base URL `https://denser.ai/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-chatbot.md) for the provider-specific parameters and requirements.

