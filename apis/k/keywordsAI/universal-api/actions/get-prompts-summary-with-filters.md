# Keywords AI: Get Prompts Summary With Filters

Retrieves filtered prompt summary statistics from Keywords AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/keywordsAI/actions/get-prompts-summary-with-filters/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Keywords AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/keywordsAI/actions/get-prompts-summary-with-filters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/keywordsAI/actions/get-prompts-summary-with-filters/run', {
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
      "total_count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `total_count` | number |  |

## Native endpoint

Through the native Keywords AI API, this operation is `POST /api/prompts/summary/` (base URL `https://api.respan.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-prompts-summary-with-filters.md) for the provider-specific parameters and requirements.

