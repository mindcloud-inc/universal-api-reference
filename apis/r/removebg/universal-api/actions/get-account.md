# Remove.bg: Get Account

Retrieves account credit balances from Remove.bg.

```
POST https://connect.mindcloud.co/v2/universal/apps/removebg/actions/get-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Remove.bg `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/removebg/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/removebg/actions/get-account/run', {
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
      "api": {
        "freeCalls": 1,
        "sizes": "string"
      },
      "credits": {
        "enterprise": 1,
        "payg": 1,
        "subscription": 1,
        "total": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `api.freeCalls` | number |  |
| `api.sizes` | string |  |
| `credits.enterprise` | number |  |
| `credits.payg` | number |  |
| `credits.subscription` | number |  |
| `credits.total` | number |  |

## Native endpoint

Through the native Remove.bg API, this operation is `GET /account` (base URL `https://api.remove.bg/v1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account.md) for the provider-specific parameters and requirements.

