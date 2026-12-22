# Wiro: Explore Models

Retrieves curated AI model collections from Wiro.

```
POST https://connect.mindcloud.co/v2/universal/apps/wiro/actions/explore-models/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wiro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wiro/actions/explore-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wiro/actions/explore-models/run', {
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
      "errors": [
        "string"
      ],
      "explore": [
        {}
      ],
      "result": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `errors` | array<string> |  |
| `explore` | array<object> |  |
| `result` | boolean |  |

## Native endpoint

Through the native Wiro API, this operation is `POST /Tool/Explore` (base URL `https://api.wiro.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/explore-models.md) for the provider-specific parameters and requirements.

