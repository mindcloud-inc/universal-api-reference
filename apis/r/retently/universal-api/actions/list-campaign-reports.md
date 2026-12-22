# Retently: List Campaign Reports

Retrieves a list of campaign reports from Retently.

```
POST https://connect.mindcloud.co/v2/universal/apps/retently/actions/list-campaign-reports/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Retently `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/retently/actions/list-campaign-reports/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/retently/actions/list-campaign-reports/run', {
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
      "campaignId": "string",
      "channel": "string",
      "deliveryStats": {},
      "isActive": true,
      "last": {},
      "metric": "string",
      "name": "Ava Chen",
      "questionsStats": [
        "string"
      ],
      "trend": [
        "string"
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaignId` | string |  |
| `channel` | string |  |
| `deliveryStats` | object |  |
| `isActive` | boolean |  |
| `last` | object |  |
| `metric` | string |  |
| `name` | string |  |
| `questionsStats` | array<string> |  |
| `trend` | array<string> |  |
| `type` | string |  |

## Native endpoint

Through the native Retently API, this operation is `GET /api/v2/reports` (base URL `https://app.retently.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-campaign-reports.md) for the provider-specific parameters and requirements.

