# BigDataCloud: Get IPv4 Address Space Monitoring

Retrieves IPv4 address space monitoring data from BigDataCloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/bigDataCloud/actions/get-ipv4-address-space-monitoring/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BigDataCloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bigDataCloud/actions/get-ipv4-address-space-monitoring/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bigDataCloud/actions/get-ipv4-address-space-monitoring/run', {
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
      "bgpDataTimeStamp": "string",
      "distribution": [
        {}
      ],
      "registryDataTimeStamp": "string",
      "totalAddresses": 1,
      "totalAnnounced": 1,
      "totalBogon": 1,
      "updated": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bgpDataTimeStamp` | string | BGP data timestamp in ISO 8601 format. |
| `distribution` | array<object> | Regional distribution of IPv4 address space data. |
| `registryDataTimeStamp` | string | Registry data timestamp in ISO 8601 format. |
| `totalAddresses` | number | Total IPv4 addresses included in the distribution. |
| `totalAnnounced` | number | Total BGP announced IPv4 addresses included in the distribution. |
| `totalBogon` | number | Total bogon IPv4 addresses announced in the distribution. |
| `updated` | string | Last updated timestamp in ISO 8601 format. |

## Native endpoint

Through the native BigDataCloud API, this operation is `GET /data/address-space-stats-ipv4` (base URL `https://api-bdc.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ipv4-address-space-monitoring.md) for the provider-specific parameters and requirements.

