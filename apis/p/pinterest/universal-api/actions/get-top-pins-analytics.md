# Pinterest: Get Top Pins Analytics

Retrieves top pin analytics from Pinterest.

```
POST https://connect.mindcloud.co/v2/universal/apps/pinterest/actions/get-top-pins-analytics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pinterest `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinterest/actions/get-top-pins-analytics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startDate": "YYYY-MM-DD",
    "endDate": "YYYY-MM-DD",
    "sortBy": "ENGAGEMENT"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pinterest/actions/get-top-pins-analytics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "startDate": "YYYY-MM-DD",
      "endDate": "YYYY-MM-DD",
      "sortBy": "ENGAGEMENT"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startDate` | string | yes | Example: `YYYY-MM-DD`. |
| `endDate` | string | yes | Example: `YYYY-MM-DD`. |
| `sortBy` | list<string> | yes | One of: `ENGAGEMENT`, `IMPRESSION`, `OUTBOUND_CLICK`, `PIN_CLICK`, `SAVE`. |
| `metricTypes` | list<string> | no | One of: `ENGAGEMENT`, `ENGAGEMENT_RATE`, `IMPRESSION`, `OUTBOUND_CLICK`, `OUTBOUND_CLICK_RATE`, `PIN_CLICK`, `PIN_CLICK_RATE`, `SAVE`, `SAVE_RATE`. Accepts multiple values in one string, delimited by `,`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Pinterest API returns.

## Native endpoint

Through the native Pinterest API, this operation is `GET user_account/analytics/top_pins` (base URL `https://api.pinterest.com/v5`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-top-pins-analytics.md) for the provider-specific parameters and requirements.

