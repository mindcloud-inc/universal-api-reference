# Typesense: Conversation Multi Search

Finds results in Typesense using conversational multi search.

```
POST https://connect.mindcloud.co/v2/universal/apps/typesense/actions/conversation-multi-search/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Typesense `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/typesense/actions/conversation-multi-search/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "searches": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/typesense/actions/conversation-multi-search/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "searches": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `searches` | object | yes | Conversation multi-search request body. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "conversation": {},
      "conversation_history": {},
      "response": {},
      "results": [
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
| `conversation` | object |  |
| `conversation_history` | object |  |
| `response` | object |  |
| `results` | array<object> |  |

## Native endpoint

Through the native Typesense API, this operation is `POST /multi_search` (base URL `https://5brh8vz1lictf0jop-1.a2.typesense.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/conversation-multi-search.md) for the provider-specific parameters and requirements.

