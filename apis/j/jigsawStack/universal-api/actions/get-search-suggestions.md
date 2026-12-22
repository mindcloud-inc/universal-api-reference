# JigsawStack: Get Search Suggestions



```
POST https://connect.mindcloud.co/v2/universal/apps/jigsawStack/actions/get-search-suggestions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a JigsawStack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jigsawStack/actions/get-search-suggestions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "What is the capital"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jigsawStack/actions/get-search-suggestions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "What is the capital"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | The partial search phrase to autocomplete. Example: `What is the capital`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_usage": {},
      "log_id": "string",
      "success": true,
      "suggestions": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_usage` | object |  |
| `log_id` | string |  |
| `success` | boolean |  |
| `suggestions` | array<string> |  |

## Native endpoint

Through the native JigsawStack API, this operation is `GET /v1/web/search/suggest` (base URL `https://api.jigsawstack.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-search-suggestions.md) for the provider-specific parameters and requirements.

