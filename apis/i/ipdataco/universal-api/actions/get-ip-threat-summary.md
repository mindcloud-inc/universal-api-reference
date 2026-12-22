# ipdata.co: Get IP Threat Summary



```
POST https://connect.mindcloud.co/v2/universal/apps/ipdataco/actions/get-ip-threat-summary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ipdata.co `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ipdataco/actions/get-ip-threat-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ipdataco/actions/get-ip-threat-summary/run', {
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
| `ip` | string | no | The IP address to look up. Default: `27.126.160.0`. Example: `27.126.160.0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "blocklists": [
        {}
      ],
      "isAnonymous": true,
      "isBogon": true,
      "isDatacenter": true,
      "isIcloudRelay": true,
      "isKnownAbuser": true,
      "isKnownAttacker": true,
      "isProxy": true,
      "isThreat": true,
      "isTor": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `blocklists` | array<object> | Blocklist matches for the IP. |
| `isAnonymous` | boolean | Whether the IP is anonymous. |
| `isBogon` | boolean | Whether the IP is a bogon. |
| `isDatacenter` | boolean | Whether the IP belongs to a datacenter. |
| `isIcloudRelay` | boolean | Whether the IP is an iCloud Private Relay address. |
| `isKnownAbuser` | boolean | Whether the IP is a known abuser. |
| `isKnownAttacker` | boolean | Whether the IP is a known attacker. |
| `isProxy` | boolean | Whether the IP is a proxy. |
| `isThreat` | boolean | Whether the IP is classified as a threat. |
| `isTor` | boolean | Whether the IP is a Tor exit node. |

## Native endpoint

Through the native ipdata.co API, this operation is `GET /:ip/threat` (base URL `https://api.ipdata.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ip-threat-summary.md) for the provider-specific parameters and requirements.

