# Routee: View Volume and Price Analytics for a range of Number Validator Records

Retrieves volume and price analytics for a range of number validator records from Routee.

```
POST https://connect.mindcloud.co/v2/universal/apps/routee/actions/view-volume-and-price-analytics-for-a-range-of-number-validator-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Routee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/routee/actions/view-volume-and-price-analytics-for-a-range-of-number-validator-records/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/routee/actions/view-volume-and-price-analytics-for-a-range-of-number-validator-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "startDate": "2026-05-07T12:00:00.000Z",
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
| `startDate` | date | yes | starting date to get reports |
| `endDate` | date | yes | ending date to get reports |

## Response

```json
{
  "success": true,
  "data": [
    {
      "details": [
        [
          {}
        ]
      ],
      "totals": {
        "timeGrouping": "string",
        "totalCount": 1,
        "totalInvalid": 1,
        "totalPrice": 1,
        "totalValid": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `details[]` | array<object> |  |
| `details[].count` | number |  |
| `details[].invalidCount` | number |  |
| `details[].price` | number |  |
| `details[].startDateTime` | string |  |
| `details[].validCount` | number |  |
| `totals` | object |  |
| `totals.timeGrouping` | string |  |
| `totals.totalCount` | number |  |
| `totals.totalInvalid` | number |  |
| `totals.totalPrice` | number |  |
| `totals.totalValid` | number |  |

## Native endpoint

Through the native Routee API, this operation is `GET /reports/my/numberValidator/volPrice` (base URL `https://connect.routee.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-volume-and-price-analytics-for-a-range-of-number-validator-records.md) for the provider-specific parameters and requirements.

