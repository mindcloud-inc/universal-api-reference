# DNSFilter: Get Network Counts



```
POST https://connect.mindcloud.co/v2/universal/apps/dNSFilter/actions/get-network-counts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DNSFilter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dNSFilter/actions/get-network-counts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dNSFilter/actions/get-network-counts/run', {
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
      "all": 1,
      "offline": 1,
      "protected": 1,
      "unprotected": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `all` | number |  |
| `offline` | number |  |
| `protected` | number |  |
| `unprotected` | number |  |

## Native endpoint

Through the native DNSFilter API, this operation is `GET /v1/networks/counts` (base URL `https://api.dnsfilter.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-network-counts.md) for the provider-specific parameters and requirements.

