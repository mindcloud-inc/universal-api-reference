# pretix: List Orders

Retrieves orders from a pretix event.

```
POST https://connect.mindcloud.co/v2/universal/apps/pretix/actions/list-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a pretix `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pretix/actions/list-orders/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pretix/actions/list-orders/run', {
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
| `email` | string | no | Only return orders created with this email address. |
| `organizer` | string | yes | pretix organizer slug. |
| `search` | string | no | Search query for matching order names, emails, or companies. |
| `event` | string | yes | pretix event slug. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "checkinAttention": true,
      "code": "string",
      "comment": "string",
      "customer": "string",
      "datetime": "string",
      "email": "ava@example.com",
      "event": "string",
      "expires": "string",
      "invoiceAddress": {},
      "locale": "string",
      "phone": "string",
      "salesChannel": "string",
      "status": "string",
      "testmode": true,
      "total": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `checkinAttention` | boolean |  |
| `code` | string |  |
| `comment` | string |  |
| `customer` | string |  |
| `datetime` | string |  |
| `email` | string |  |
| `event` | string |  |
| `expires` | string |  |
| `invoiceAddress` | object |  |
| `locale` | string |  |
| `phone` | string |  |
| `salesChannel` | string |  |
| `status` | string |  |
| `testmode` | boolean |  |
| `total` | string |  |

## Native endpoint

Through the native pretix API, this operation is `GET /organizers/:organizer/events/:event/orders/` (base URL `https://pretix.eu/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-orders.md) for the provider-specific parameters and requirements.

