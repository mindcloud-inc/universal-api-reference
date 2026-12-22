# Bouncify: Get Credit Balance

Retrieves credit balance information from Bouncify.

```
POST https://connect.mindcloud.co/v2/universal/apps/bouncify/actions/get-credit-balance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bouncify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bouncify/actions/get-credit-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bouncify/actions/get-credit-balance/run', {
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
      "creditsInfo": {
        "creditsRemaining": 1,
        "paygCredit": 1,
        "subscriptionCredit": 1
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creditsInfo.creditsRemaining` | number | Remaining credits across the account. |
| `creditsInfo.paygCredit` | number | Remaining pay-as-you-go credits. |
| `creditsInfo.subscriptionCredit` | number | Remaining subscription credits. |
| `success` | boolean | Whether the balance lookup succeeded. |

## Native endpoint

Through the native Bouncify API, this operation is `GET /info` (base URL `https://api.bouncify.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-credit-balance.md) for the provider-specific parameters and requirements.

