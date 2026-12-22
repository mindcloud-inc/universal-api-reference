# urlscan.io: Get Malicious Lookup



```
POST https://connect.mindcloud.co/v2/universal/apps/urlscanio/actions/get-malicious-lookup/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a urlscan.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/urlscanio/actions/get-malicious-lookup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/urlscanio/actions/get-malicious-lookup/run', {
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
      "count": 1,
      "firstSeen": "string",
      "lastSeen": "string",
      "observable": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `firstSeen` | string |  |
| `lastSeen` | string |  |
| `observable` | string |  |
| `type` | string |  |

## Native endpoint

Through the native urlscan.io API, this operation is `GET /api/v1/malicious/{type}/{value}` (base URL `https://urlscan.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-malicious-lookup.md) for the provider-specific parameters and requirements.

