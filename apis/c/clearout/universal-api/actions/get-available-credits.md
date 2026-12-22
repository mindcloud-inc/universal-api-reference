# Clearout: Get Available Credits

Retrieves available credits from your Clearout account.

```
POST https://connect.mindcloud.co/v2/universal/apps/clearout/actions/get-available-credits/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clearout `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clearout/actions/get-available-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clearout/actions/get-available-credits/run', {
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
      "availableCredits": 1,
      "credits": {
        "available": 1,
        "availableDailyVerifyLimit": "string",
        "resetDailyVerifyLimitDate": "string",
        "subs": "string",
        "total": 1
      },
      "lowCreditBalanceMinThreshold": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availableCredits` | number |  |
| `credits` | object |  |
| `credits.available` | number |  |
| `credits.availableDailyVerifyLimit` | string |  |
| `credits.resetDailyVerifyLimitDate` | string |  |
| `credits.subs` | string |  |
| `credits.total` | number |  |
| `lowCreditBalanceMinThreshold` | number |  |

## Native endpoint

Through the native Clearout API, this operation is `GET /email_verify/getcredits` (base URL `https://api.clearout.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-available-credits.md) for the provider-specific parameters and requirements.

