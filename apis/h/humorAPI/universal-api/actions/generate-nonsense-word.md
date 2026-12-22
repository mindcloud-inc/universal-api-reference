# Humor API: Generate Nonsense Word



```
POST https://connect.mindcloud.co/v2/universal/apps/humorAPI/actions/generate-nonsense-word/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Humor API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/humorAPI/actions/generate-nonsense-word/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/humorAPI/actions/generate-nonsense-word/run', {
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
      "rating": 1,
      "word": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `rating` | number |  |
| `word` | string |  |

## Native endpoint

Through the native Humor API API, this operation is `GET /words/nonsense/random` (base URL `https://api.humorapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/generate-nonsense-word.md) for the provider-specific parameters and requirements.

