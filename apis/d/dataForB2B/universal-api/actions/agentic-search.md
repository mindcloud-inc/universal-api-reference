# DataForB2B: Agentic Search

Searches DataForB2B with a prompt.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataForB2B/actions/agentic-search/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DataForB2B `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataForB2B/actions/agentic-search/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "Find software engineers at Google",
    "category": "people"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataForB2B/actions/agentic-search/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "Find software engineers at Google",
      "category": "people"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Natural-language query to run against DataForB2B. Default: `Find software engineers at Google`. |
| `category` | string | yes | Search category, such as people or company. Default: `people`. |
| `count` | number | no | Maximum number of results to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "query_interpretation": {},
      "results": [
        {}
      ],
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `query_interpretation` | object |  |
| `results` | array<object> |  |
| `total` | number |  |

## Native endpoint

Through the native DataForB2B API, this operation is `POST /search/llm` (base URL `https://api.dataforb2b.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/agentic-search.md) for the provider-specific parameters and requirements.

