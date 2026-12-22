# pretix: List Order Positions

Retrieves order positions from a pretix event.

```
POST https://connect.mindcloud.co/v2/universal/apps/pretix/actions/list-order-positions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a pretix `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pretix/actions/list-order-positions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizer": "string",
    "event": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pretix/actions/list-order-positions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizer": "string",
      "event": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `order` | string | no | Optional order code filter for order positions. |
| `organizer` | string | yes | pretix organizer slug. |
| `event` | string | yes | pretix event slug. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attendeeEmail": "ava@example.com",
      "attendeeName": "Ava Chen",
      "canceled": true,
      "city": "string",
      "company": "string",
      "country": "string",
      "id": 1,
      "item": 1,
      "order": "string",
      "positionid": 1,
      "price": "string",
      "state": "string",
      "street": "string",
      "variation": 1,
      "voucher": 1,
      "zipcode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attendeeEmail` | string |  |
| `attendeeName` | string |  |
| `canceled` | boolean |  |
| `city` | string |  |
| `company` | string |  |
| `country` | string |  |
| `id` | number |  |
| `item` | number |  |
| `order` | string |  |
| `positionid` | number |  |
| `price` | string |  |
| `state` | string |  |
| `street` | string |  |
| `variation` | number |  |
| `voucher` | number |  |
| `zipcode` | string |  |

## Native endpoint

Through the native pretix API, this operation is `GET /organizers/:organizer/events/:event/orderpositions/` (base URL `https://pretix.eu/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-order-positions.md) for the provider-specific parameters and requirements.

