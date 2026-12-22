# DeepSeek: Get User Balance



```
POST https://connect.mindcloud.co/v2/universal/apps/deepSeek/actions/get-user-balance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DeepSeek `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepSeek/actions/get-user-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepSeek/actions/get-user-balance/run', {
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
      "balanceInfos": [
        {
          "currency": "string",
          "grantedBalance": "string",
          "toppedUpBalance": "string",
          "totalBalance": "string"
        }
      ],
      "isAvailable": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `balanceInfos[].currency` | string |  |
| `balanceInfos[].grantedBalance` | string |  |
| `balanceInfos[].toppedUpBalance` | string |  |
| `balanceInfos[].totalBalance` | string |  |
| `isAvailable` | boolean |  |

## Native endpoint

Through the native DeepSeek API, this operation is `GET /user/balance` (base URL `https://api.deepseek.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-balance.md) for the provider-specific parameters and requirements.

