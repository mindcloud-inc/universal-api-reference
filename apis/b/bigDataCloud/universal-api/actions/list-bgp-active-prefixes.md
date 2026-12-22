# BigDataCloud: List BGP Active Prefixes

Retrieves active BGP prefixes from BigDataCloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/bigDataCloud/actions/list-bgp-active-prefixes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BigDataCloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bigDataCloud/actions/list-bgp-active-prefixes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bigDataCloud/actions/list-bgp-active-prefixes/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bogonsOnly` | boolean | no | Limit the response to bogon routes only. Default: `false`. Example: `false`. |
| `batchSize` | number | no | Requested batch size. Maximum value is 1000. Example: `10`. |
| `offset` | number | no | Number of entries to skip. Default: `0`. Example: `0`. |
| `sort` | string | no | Sort by bgpPrefix, bgpPrefixNetworkAddress, bgpPrefixLastAddress, registryStatus, isBogon, isAnnounced, or carriers. Default: `bgpPrefixNetworkAddress`. Example: `bgpPrefixNetworkAddress`. |
| `order` | string | no | Sort order: asc or desc. Default: `asc`. Example: `asc`. |
| `asn` | string | no | Autonomous System Number as numeric or ASN format. Example: `AS14618`. |
| `localityLanguage` | string | no | Preferred language for localized country names. Default: `en`. Example: `en`. |
| `isv4` | boolean | no | When false, the response lists IPv6 prefixes. If omitted, IPv4 is assumed. Example: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "batch": 1,
      "offset": 1,
      "prefixes": [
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
| `batch` | number | Number of entries in the current batch. |
| `offset` | number | Number of entries skipped in the result. |
| `prefixes` | array<object> | Array of prefix entries returned for the current batch. |
| `total` | number | Total prefixes found. |

## Native endpoint

Through the native BigDataCloud API, this operation is `GET /data/prefixes-list` (base URL `https://api-bdc.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-bgp-active-prefixes.md) for the provider-specific parameters and requirements.

