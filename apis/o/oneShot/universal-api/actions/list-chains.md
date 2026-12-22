# 1Shot: List Chains

Retrieves supported blockchain networks from 1Shot API.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneShot/actions/list-chains/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 1Shot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneShot/actions/list-chains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneShot/actions/list-chains/run', {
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
      "averageBlockMiningTime": 1,
      "chainId": 1,
      "name": "Ava Chen",
      "nativeCurrency": {
        "decimals": 1,
        "name": "Ava Chen",
        "symbol": "string"
      },
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `averageBlockMiningTime` | number |  |
| `chainId` | number |  |
| `name` | string |  |
| `nativeCurrency.decimals` | number |  |
| `nativeCurrency.name` | string |  |
| `nativeCurrency.symbol` | string |  |
| `type` | string |  |

## Native endpoint

Through the native 1Shot API, this operation is `GET /chains` (base URL `https://api.1shotapi.com/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-chains.md) for the provider-specific parameters and requirements.

