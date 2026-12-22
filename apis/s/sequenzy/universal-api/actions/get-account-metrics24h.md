# Sequenzy: Get Account Metrics (24h)

Retrieves 24-hour account engagement metrics from Sequenzy.

```
POST https://connect.mindcloud.co/v2/universal/apps/sequenzy/actions/get-account-metrics24h/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sequenzy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sequenzy/actions/get-account-metrics24h/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sequenzy/actions/get-account-metrics24h/run', {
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
      "period": "string",
      "stats": {
        "clicked": 1,
        "clickRate": 1,
        "delivered": 1,
        "deliveryRate": 1,
        "opened": 1,
        "openRate": 1,
        "sent": 1,
        "unsubscribed": 1,
        "unsubscribeRate": 1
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
| `period` | string |  |
| `stats.clicked` | number |  |
| `stats.clickRate` | number |  |
| `stats.delivered` | number |  |
| `stats.deliveryRate` | number |  |
| `stats.opened` | number |  |
| `stats.openRate` | number |  |
| `stats.sent` | number |  |
| `stats.unsubscribed` | number |  |
| `stats.unsubscribeRate` | number |  |
| `success` | boolean |  |

## Native endpoint

Through the native Sequenzy API, this operation is `GET /metrics` (base URL `https://api.sequenzy.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account-metrics24h.md) for the provider-specific parameters and requirements.

