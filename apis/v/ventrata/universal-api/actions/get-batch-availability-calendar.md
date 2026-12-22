# Ventrata: Get Batch Availability Calendar

Retrieves batch availability calendar data from Ventrata.

```
POST https://connect.mindcloud.co/v2/universal/apps/ventrata/actions/get-batch-availability-calendar/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ventrata `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ventrata/actions/get-batch-availability-calendar/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ventrata/actions/get-batch-availability-calendar/run', {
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
      "availabilityLocalStartTimes": [
        "string"
      ],
      "available": true,
      "limitPaxCount": 1,
      "localDate": "2026-05-07T12:00:00.000Z",
      "noShows": 1,
      "openingHours": [
        {
          "from": "string",
          "to": "string"
        }
      ],
      "optionId": "string",
      "paxCount": 1,
      "paxWeight": 1,
      "productId": "string",
      "status": "string",
      "statusCode": "string",
      "statusMessage": "string",
      "totalNoShows": 1,
      "totalPaxCount": 1,
      "totalPaxWeight": 1,
      "utcCutoffAt": "2026-05-07T12:00:00.000Z",
      "weightUnit": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availabilityLocalStartTimes[]` | string |  |
| `available` | boolean |  |
| `limitPaxCount` | number |  |
| `localDate` | date |  |
| `noShows` | number |  |
| `openingHours[].from` | string |  |
| `openingHours[].to` | string |  |
| `optionId` | string |  |
| `paxCount` | number |  |
| `paxWeight` | number |  |
| `productId` | string |  |
| `status` | string |  |
| `statusCode` | string |  |
| `statusMessage` | string |  |
| `totalNoShows` | number |  |
| `totalPaxCount` | number |  |
| `totalPaxWeight` | number |  |
| `utcCutoffAt` | date |  |
| `weightUnit` | string |  |

## Native endpoint

Through the native Ventrata API, this operation is `POST octo/availability/calendar/batch` (base URL `https://api.ventrata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-batch-availability-calendar.md) for the provider-specific parameters and requirements.

