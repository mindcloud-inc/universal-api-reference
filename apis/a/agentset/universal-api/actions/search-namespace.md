# Agentset: Search Namespace

Searches an Agentset namespace by query.

```
POST https://connect.mindcloud.co/v2/universal/apps/agentset/actions/search-namespace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agentset `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agentset/actions/search-namespace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "namespaceId": "Ava Chen",
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agentset/actions/search-namespace/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "namespaceId": "Ava Chen",
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `namespaceId` | string | yes | The Agentset namespace ID, prefixed with ns_. |
| `query` | string | yes | The search query text. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "id": "string",
        "metadata": {},
        "relationships": {},
        "rerankScore": 1,
        "score": 1,
        "text": "string"
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `data.id` | string |  |
| `data.metadata` | object |  |
| `data.relationships` | object |  |
| `data.rerankScore` | number |  |
| `data.score` | number |  |
| `data.text` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Agentset API, this operation is `POST /v1/namespace/:namespaceId/search` (base URL `https://api.agentset.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-namespace.md) for the provider-specific parameters and requirements.

