# TPSCheck: Get credits



```
POST https://connect.mindcloud.co/v2/universal/apps/tPSCheck/actions/get-credits/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TPSCheck `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tPSCheck/actions/get-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tPSCheck/actions/get-credits/run', {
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
      "monthlyLimit": 1,
      "plan": "string",
      "requestsRemaining": 1,
      "requestsUsed": 1,
      "resetDate": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `monthlyLimit` | number | Total requests allowed this billing period. |
| `plan` | string | Current subscription plan name. |
| `requestsRemaining` | number | Number of requests still available this period. |
| `requestsUsed` | number | Number of API requests made this billing period. |
| `resetDate` | date | When usage resets in ISO 8601 format. |

## Native endpoint

Through the native TPSCheck API, this operation is `GET /credits` (base URL `https://api.tpscheck.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-credits.md) for the provider-specific parameters and requirements.

