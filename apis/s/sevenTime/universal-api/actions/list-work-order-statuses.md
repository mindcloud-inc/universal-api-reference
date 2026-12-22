# Seven Time: List Work Order Statuses

Retrieves work order statuses from Seven Time.

```
POST https://connect.mindcloud.co/v2/universal/apps/sevenTime/actions/list-work-order-statuses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Seven Time `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sevenTime/actions/list-work-order-statuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sevenTime/actions/list-work-order-statuses/run', {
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
      "closedStatus": true,
      "color": "string",
      "Id": "string",
      "inProgressStatus": true,
      "internalId": 1,
      "isActive": true,
      "plannedStatus": true,
      "statusName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `closedStatus` | boolean |  |
| `color` | string |  |
| `Id` | string |  |
| `inProgressStatus` | boolean |  |
| `internalId` | number |  |
| `isActive` | boolean |  |
| `plannedStatus` | boolean |  |
| `statusName` | string |  |

## Native endpoint

Through the native Seven Time API, this operation is `GET /workOrderStatuses` (base URL `https://app.seventime.se/api/2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-work-order-statuses.md) for the provider-specific parameters and requirements.

