# Finnhub: List IPO Calendar

Retrieves the IPO calendar from Finnhub.

```
POST https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/list-ipo-calendar/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Finnhub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/list-ipo-calendar/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "2026-04-01",
    "to": "2026-04-30"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/list-ipo-calendar/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "2026-04-01",
      "to": "2026-04-30"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | string | yes | Start date in YYYY-MM-DD format. Example: `2026-04-01`. |
| `to` | string | yes | End date in YYYY-MM-DD format. Example: `2026-04-30`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ipoCalendar": {
        "date": "2026-05-07T12:00:00.000Z",
        "exchange": "string",
        "name": "Ava Chen",
        "numberOfShares": 1,
        "price": "string",
        "status": "string",
        "symbol": "string",
        "totalSharesValue": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ipoCalendar` | array<object> |  |
| `ipoCalendar.date` | date |  |
| `ipoCalendar.exchange` | string |  |
| `ipoCalendar.name` | string |  |
| `ipoCalendar.numberOfShares` | number |  |
| `ipoCalendar.price` | string |  |
| `ipoCalendar.status` | string |  |
| `ipoCalendar.symbol` | string |  |
| `ipoCalendar.totalSharesValue` | number |  |

## Native endpoint

Through the native Finnhub API, this operation is `GET /calendar/ipo` (base URL `https://finnhub.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-ipo-calendar.md) for the provider-specific parameters and requirements.

