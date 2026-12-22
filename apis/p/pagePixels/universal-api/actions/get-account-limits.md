# PagePixels: Get Account Limits



```
POST https://connect.mindcloud.co/v2/universal/apps/pagePixels/actions/get-account-limits/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PagePixels `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pagePixels/actions/get-account-limits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pagePixels/actions/get-account-limits/run', {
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
      "aiAnalysisRequestsCurrentMonthUsage": 1,
      "aiAnalysisRequestsLimit": 1,
      "realLocationBandwidthCurrentMonthUsageInBytes": 1,
      "realLocationBandwidthLimitInBytes": 1,
      "screenshotCurrentMonthUsage": 1,
      "screenshotLimit": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aiAnalysisRequestsCurrentMonthUsage` | number | The AI analysis requests used in the current month. |
| `aiAnalysisRequestsLimit` | number | The AI analysis request limit for the current month. |
| `realLocationBandwidthCurrentMonthUsageInBytes` | number | The real location bandwidth used in the current month in bytes. |
| `realLocationBandwidthLimitInBytes` | number | The monthly real location bandwidth limit in bytes. |
| `screenshotCurrentMonthUsage` | number | The screenshot requests used in the current month. |
| `screenshotLimit` | number | The screenshot request limit for the current month. |

## Native endpoint

Through the native PagePixels API, this operation is `GET /account_limits` (base URL `https://api.pagepixels.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account-limits.md) for the provider-specific parameters and requirements.

