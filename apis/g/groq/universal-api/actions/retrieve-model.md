# Groq: Retrieve Model

Retrieves a model from Groq.

```
POST https://connect.mindcloud.co/v2/universal/apps/groq/actions/retrieve-model/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Groq `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/groq/actions/retrieve-model/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "modelId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/groq/actions/retrieve-model/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "modelId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `modelId` | string | yes | The Groq model identifier to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "contextWindow": 1,
      "created": 1,
      "id": "string",
      "maxCompletionTokens": 1,
      "object": "string",
      "ownedBy": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `contextWindow` | number |  |
| `created` | number |  |
| `id` | string |  |
| `maxCompletionTokens` | number |  |
| `object` | string |  |
| `ownedBy` | string |  |

## Native endpoint

Through the native Groq API, this operation is `GET /openai/v1/models/:model` (base URL `https://api.groq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-model.md) for the provider-specific parameters and requirements.

