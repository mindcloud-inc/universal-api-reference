# Lunch Money: Get current user



```
POST https://connect.mindcloud.co/v2/universal/apps/lunchMoney/actions/get-me/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lunch Money `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lunchMoney/actions/get-me/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lunchMoney/actions/get-me/run', {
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
      "accountId": 1,
      "apiKeyLabel": "string",
      "budgetName": "Ava Chen",
      "email": "ava@example.com",
      "id": 1,
      "name": "Ava Chen",
      "primaryCurrency": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | number |  |
| `apiKeyLabel` | string |  |
| `budgetName` | string |  |
| `email` | string |  |
| `id` | number |  |
| `name` | string |  |
| `primaryCurrency` | string |  |

## Native endpoint

Through the native Lunch Money API, this operation is `GET /me` (base URL `https://api.lunchmoney.dev/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-me.md) for the provider-specific parameters and requirements.

