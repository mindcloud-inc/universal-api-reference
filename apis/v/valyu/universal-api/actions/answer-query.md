# Valyu: Answer Query



```
POST https://connect.mindcloud.co/v2/universal/apps/valyu/actions/answer-query/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Valyu `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/valyu/actions/answer-query/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "Ask a question to answer"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/valyu/actions/answer-query/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "Ask a question to answer"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | The question or research query to answer. Example: `Ask a question to answer`. |
| `search_type` | string | no | Controls which data sources are searched for the answer. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ai_usage": {},
      "contents": "string",
      "cost": {},
      "original_query": "string",
      "search_metadata": {},
      "search_results": [
        {}
      ],
      "success": true,
      "tx_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ai_usage` | object |  |
| `contents` | string |  |
| `cost` | object |  |
| `original_query` | string |  |
| `search_metadata` | object |  |
| `search_results` | array<object> |  |
| `success` | boolean |  |
| `tx_id` | string |  |

## Native endpoint

Through the native Valyu API, this operation is `POST /answer` (base URL `https://api.valyu.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/answer-query.md) for the provider-specific parameters and requirements.

