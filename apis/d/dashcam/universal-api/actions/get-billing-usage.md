# Dashcam: Get Billing Usage

Retrieves billing usage from Dashcam.

```
POST https://connect.mindcloud.co/v2/universal/apps/dashcam/actions/get-billing-usage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dashcam `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dashcam/actions/get-billing-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dashcam/actions/get-billing-usage/run', {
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
      "accountStartDate": 1,
      "daily": {},
      "includedMinutes": 1,
      "includedSeconds": 1,
      "isTrialUser": true,
      "monthly": {},
      "plan": "string",
      "pricing": {},
      "remainingMinutes": 1,
      "remainingSeconds": 1,
      "totalUsedMinutes": 1,
      "totalUsedSeconds": 1,
      "unlimited": true,
      "usagePercentage": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountStartDate` | number |  |
| `daily` | object |  |
| `includedMinutes` | number |  |
| `includedSeconds` | number |  |
| `isTrialUser` | boolean |  |
| `monthly` | object |  |
| `plan` | string |  |
| `pricing` | object |  |
| `remainingMinutes` | number |  |
| `remainingSeconds` | number |  |
| `totalUsedMinutes` | number |  |
| `totalUsedSeconds` | number |  |
| `unlimited` | boolean |  |
| `usagePercentage` | number |  |

## Native endpoint

Through the native Dashcam API, this operation is `GET /api/billing/usage` (base URL `https://api.testdriver.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-billing-usage.md) for the provider-specific parameters and requirements.

