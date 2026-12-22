# PiAPI/Luma (unofficial): Get PiAPI Account Info

Retrieves connected account details from PiAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/piAPILumaUnofficial/actions/get-piapi-account-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PiAPI/Luma (unofficial) `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPILumaUnofficial/actions/get-piapi-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piAPILumaUnofficial/actions/get-piapi-account-info/run', {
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
        "id": 1,
        "name": "Ava Chen",
        "plan": "string",
        "platform": "string",
        "type": "string",
        "wallet": {
          "luma_remain": 1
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
| `code` | number | PiAPI status code. |
| `data` | object | PiAPI account payload. |
| `data.id` | number | Account identifier. |
| `data.name` | string | Account display name. |
| `data.plan` | string | Current PiAPI plan. |
| `data.platform` | string | Provider platform token. |
| `data.type` | string | Account billing type. |
| `data.wallet` | object | Wallet and credit balances. |
| `data.wallet.luma_remain` | number | Remaining Luma balance reported by PiAPI. |
| `message` | string | PiAPI status message. |

## Native endpoint

Through the native PiAPI/Luma (unofficial) API, this operation is `GET /account/info` (base URL `https://api.piapi.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-piapi-account-info.md) for the provider-specific parameters and requirements.

