# Reoon Email Verifier: Check Account Balance



```
POST https://connect.mindcloud.co/v2/universal/apps/reoonEmailVerifier/actions/check-account-balance/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reoon Email Verifier `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reoonEmailVerifier/actions/check-account-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reoonEmailVerifier/actions/check-account-balance/run', {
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
      "api_status": "string",
      "remaining_daily_credits": 1,
      "remaining_instant_credits": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `api_status` | string |  |
| `remaining_daily_credits` | number |  |
| `remaining_instant_credits` | number |  |
| `status` | string |  |

## Native endpoint

Through the native Reoon Email Verifier API, this operation is `GET /check-account-balance/` (base URL `https://emailverifier.reoon.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-account-balance.md) for the provider-specific parameters and requirements.

