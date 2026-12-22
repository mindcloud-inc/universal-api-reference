# Seven Time: List Time Categories

Retrieves time categories from Seven Time.

```
POST https://connect.mindcloud.co/v2/universal/apps/sevenTime/actions/list-time-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Seven Time `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sevenTime/actions/list-time-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sevenTime/actions/list-time-categories/run', {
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
      "articleNumber": "string",
      "color": "string",
      "description": "string",
      "Id": "string",
      "isAbsenceType": true,
      "isActive": true,
      "isInvoiceable": true,
      "isMachineTime": true,
      "isUnsocialHour": true,
      "isVacation": true,
      "isWorkTime": true,
      "name": "Ava Chen",
      "presenceCode": "string",
      "pricePerHour": 1,
      "requirePreAttest": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `articleNumber` | string |  |
| `color` | string |  |
| `description` | string |  |
| `Id` | string |  |
| `isAbsenceType` | boolean |  |
| `isActive` | boolean |  |
| `isInvoiceable` | boolean |  |
| `isMachineTime` | boolean |  |
| `isUnsocialHour` | boolean |  |
| `isVacation` | boolean |  |
| `isWorkTime` | boolean |  |
| `name` | string |  |
| `presenceCode` | string |  |
| `pricePerHour` | number |  |
| `requirePreAttest` | boolean |  |

## Native endpoint

Through the native Seven Time API, this operation is `GET /timeCategories` (base URL `https://app.seventime.se/api/2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-time-categories.md) for the provider-specific parameters and requirements.

