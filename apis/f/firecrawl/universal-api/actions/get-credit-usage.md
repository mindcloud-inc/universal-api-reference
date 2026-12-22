# Firecrawl: Get Credit Usage

Retrieves credit usage from Firecrawl.

```
POST https://connect.mindcloud.co/v2/universal/apps/firecrawl/actions/get-credit-usage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Firecrawl `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/firecrawl/actions/get-credit-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/firecrawl/actions/get-credit-usage/run', {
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
      "billingPeriodEnd": "2026-05-07T12:00:00.000Z",
      "billingPeriodStart": "2026-05-07T12:00:00.000Z",
      "planCredits": 1,
      "remainingCredits": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billingPeriodEnd` | date |  |
| `billingPeriodStart` | date |  |
| `planCredits` | number |  |
| `remainingCredits` | number |  |

## Native endpoint

Through the native Firecrawl API, this operation is `GET /team/credit-usage` (base URL `https://api.firecrawl.dev/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-credit-usage.md) for the provider-specific parameters and requirements.

