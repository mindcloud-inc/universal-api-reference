# Signaturit: Get Credits

Retrieves account credits from Signaturit.

```
POST https://connect.mindcloud.co/v2/universal/apps/signaturit/actions/get-credits/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Signaturit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signaturit/actions/get-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signaturit/actions/get-credits/run', {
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
      "currentPeriod": {
        "from": "string",
        "to": "string"
      },
      "period": "string",
      "quantity": 1,
      "remainingCredits": 1,
      "type": "string",
      "usedCredits": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currentPeriod.from` | string |  |
| `currentPeriod.to` | string |  |
| `period` | string |  |
| `quantity` | number |  |
| `remainingCredits` | number |  |
| `type` | string |  |
| `usedCredits` | number |  |

## Native endpoint

Through the native Signaturit API, this operation is `GET /account/credits.json` (base URL `https://api.sandbox.signaturit.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-credits.md) for the provider-specific parameters and requirements.

