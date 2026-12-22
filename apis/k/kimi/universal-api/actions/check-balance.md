# Kimi: Check Balance

Retrieves your account balance from Kimi.

```
POST https://connect.mindcloud.co/v2/universal/apps/kimi/actions/check-balance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kimi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kimi/actions/check-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kimi/actions/check-balance/run', {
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
        "availableBalance": 1,
        "cashBalance": 1,
        "voucherBalance": 1
      },
      "scode": "string",
      "status": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number | Provider response code. |
| `data` | object | Balance information. |
| `data.availableBalance` | number | Available balance. |
| `data.cashBalance` | number | Cash balance. |
| `data.voucherBalance` | number | Voucher balance. |
| `scode` | string | Provider status code. |
| `status` | boolean | Whether the balance request succeeded. |

## Native endpoint

Through the native Kimi API, this operation is `GET /v1/users/me/balance` (base URL `https://api.moonshot.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-balance.md) for the provider-specific parameters and requirements.

