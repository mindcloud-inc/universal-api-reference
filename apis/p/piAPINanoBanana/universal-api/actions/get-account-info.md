# PiAPI/NanoBanana: Get Account Info



```
POST https://connect.mindcloud.co/v2/universal/apps/piAPINanoBanana/actions/get-account-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PiAPI/NanoBanana `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPINanoBanana/actions/get-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piAPINanoBanana/actions/get-account-info/run', {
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
      "code": 1,
      "data": {
        "account_group": "string",
        "id": 1,
        "is_enable": true,
        "name": "Ava Chen",
        "plan": "string",
        "platform": "string",
        "type": "string",
        "wallet": {
          "gpts_remain": 1,
          "llm_remain": 1,
          "point_frozen": 1,
          "point_remain": 1,
          "point_used": 1
        }
      },
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number |  |
| `data.account_group` | string |  |
| `data.id` | number |  |
| `data.is_enable` | boolean |  |
| `data.name` | string |  |
| `data.plan` | string |  |
| `data.platform` | string |  |
| `data.type` | string |  |
| `data.wallet.gpts_remain` | number |  |
| `data.wallet.llm_remain` | number |  |
| `data.wallet.point_frozen` | number |  |
| `data.wallet.point_remain` | number |  |
| `data.wallet.point_used` | number |  |
| `message` | string |  |

## Native endpoint

Through the native PiAPI/NanoBanana API, this operation is `GET /account/info` (base URL `https://api.piapi.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account-info.md) for the provider-specific parameters and requirements.

