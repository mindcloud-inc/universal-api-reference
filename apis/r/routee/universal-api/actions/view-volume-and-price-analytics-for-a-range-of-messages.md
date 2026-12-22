# Routee: View Volume and Price Analytics for a range of Messages

Retrieves volume and price analytics for a range of messages from Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/view-volume-and-price-analytics-for-a-range-of-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/view-volume-and-price-analytics-for-a-range-of-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startDate": "2026-05-07T12:00:00.000Z",
    "endDate": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/view-volume-and-price-analytics-for-a-range-of-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "startDate": "string",
      "startDate": "2026-05-07T12:00:00.000Z",
      "endDate": "string",
      "endDate": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startDate` | string | yes |  |
| `startDate` | date | yes | The starting Date of the request |
| `endDate` | string | yes |  |
| `endDate` | date | yes | The ending date of the request |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "country": "string",
      "deliveredCount": 1,
      "failedCount": 1,
      "mcc": "string",
      "mnc": "string",
      "operator": "string",
      "price": 1,
      "queuedCount": 1,
      "sentCount": 1,
      "smsCampaignId": "string",
      "startDateTime": "string",
      "timeGrouping": "string",
      "undeliveredCount": 1,
      "unsentCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `country` | string |  |
| `deliveredCount` | number |  |
| `failedCount` | number |  |
| `mcc` | string |  |
| `mnc` | string |  |
| `operator` | string |  |
| `price` | number |  |
| `queuedCount` | number |  |
| `sentCount` | number |  |
| `smsCampaignId` | string |  |
| `startDateTime` | string |  |
| `timeGrouping` | string |  |
| `undeliveredCount` | number |  |
| `unsentCount` | number |  |

## Native endpoint

Through the native Routee API, this operation is `GET /reports/my/volPrice` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-volume-and-price-analytics-for-a-range-of-messages.md) for the provider-specific parameters and requirements.

