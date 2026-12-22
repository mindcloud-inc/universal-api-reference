# Graphor: Ask Documents

Retrieves answers about your documents from Graphor.

```
POST https://connect.mindcloud.co/v2/universal/apps/graphor/actions/ask-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Graphor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/graphor/actions/ask-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "question": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/graphor/actions/ask-documents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "question": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileIds` | string | no | Optional list of file IDs to scope the answer to specific documents. |
| `question` | string | yes | The natural-language question to ask about the ingested documents. |
| `thinkingLevel` | string | no | Optional thinking level: fast, balanced, or accurate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "answer": "string",
      "conversationId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `answer` | string |  |
| `conversationId` | string |  |

## Native endpoint

Through the native Graphor API, this operation is `POST /ask-sources` (base URL `https://sources.graphorlm.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/ask-documents.md) for the provider-specific parameters and requirements.

