# Famulor AI - Voice Agent: List Knowledge Base Documents

Retrieves documents from a Famulor knowledge base.

```
POST https://connect.mindcloud.co/v2/universal/apps/famulorAIVoiceAgent/actions/list-knowledge-base-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Famulor AI - Voice Agent `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/famulorAIVoiceAgent/actions/list-knowledge-base-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "knowledgebaseId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/famulorAIVoiceAgent/actions/list-knowledge-base-documents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "knowledgebaseId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `knowledgebaseId` | number | yes | Famulor knowledge base ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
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
| `data` | array<object> | Knowledge base document records. |

## Native endpoint

Through the native Famulor AI - Voice Agent API, this operation is `GET /user/knowledgebases/:knowledgebaseId/documents` (base URL `https://app.famulor.de/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-knowledge-base-documents.md) for the provider-specific parameters and requirements.

