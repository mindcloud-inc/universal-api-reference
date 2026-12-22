# JotUrl: Get Last URL

Retrieves recent tracking links from JotUrl.

```
POST https://connect.mindcloud.co/v2/universal/apps/jotUrl/actions/get-last-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a JotUrl `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jotUrl/actions/get-last-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jotUrl/actions/get-last-url/run', {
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
      "creation": "string",
      "id": "string",
      "short_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creation` | string |  |
| `id` | string |  |
| `short_url` | string |  |

## Native endpoint

Through the native JotUrl API, this operation is `GET /urls/last` (base URL `https://joturl.com/a/i1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-last-url.md) for the provider-specific parameters and requirements.

