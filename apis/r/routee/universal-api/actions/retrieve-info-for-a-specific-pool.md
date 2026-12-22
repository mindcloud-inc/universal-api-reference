# Routee: Retrieve info for a specific Pool

Retrieves info for a specific pool from Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-info-for-a-specific-pool/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-info-for-a-specific-pool/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "poolid": "string",
    "poolId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/retrieve-info-for-a-specific-pool/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "poolid": "string",
      "poolId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `poolid` | string | yes | The tracking id of the pool. |
| `poolId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "poolId": "string",
      "poolName": "Ava Chen",
      "smsSettings": {
        "callback": {
          "strategy": "string",
          "url": "https://example.com"
        },
        "defaultCountry": "string",
        "geomatch": true,
        "sticky": true,
        "transcode": true
      },
      "totalNumbers": 1,
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `poolId` | string |  |
| `poolName` | string |  |
| `smsSettings` | object |  |
| `smsSettings.callback` | object |  |
| `smsSettings.callback.strategy` | string |  |
| `smsSettings.callback.url` | string |  |
| `smsSettings.defaultCountry` | string |  |
| `smsSettings.geomatch` | boolean |  |
| `smsSettings.sticky` | boolean |  |
| `smsSettings.transcode` | boolean |  |
| `totalNumbers` | number |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Routee API, this operation is `GET /pools/my/:poolId` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-info-for-a-specific-pool.md) for the provider-specific parameters and requirements.

