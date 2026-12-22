# pretix: List Item Variations

Retrieves item variations from pretix.

```
POST https://connect.mindcloud.co/v2/universal/apps/pretix/actions/list-item-variations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a pretix `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pretix/actions/list-item-variations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizer": "string",
    "event": "string",
    "item": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pretix/actions/list-item-variations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizer": "string",
      "event": "string",
      "item": "string"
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
| `organizer` | string | yes | pretix organizer slug. |
| `event` | string | yes | pretix event slug. |
| `item` | string | yes | pretix item ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "allSalesChannels": true,
      "availableFrom": "string",
      "availableUntil": "string",
      "checkinAttention": true,
      "checkinText": "string",
      "defaultPrice": "string",
      "description": {},
      "id": 1,
      "limitSalesChannels": [
        "string"
      ],
      "position": 1,
      "price": "string",
      "requireApproval": true,
      "requireMembership": true,
      "requireMembershipTypes": [
        1
      ],
      "value": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `allSalesChannels` | boolean |  |
| `availableFrom` | string |  |
| `availableUntil` | string |  |
| `checkinAttention` | boolean |  |
| `checkinText` | string |  |
| `defaultPrice` | string |  |
| `description` | object |  |
| `id` | number |  |
| `limitSalesChannels[]` | string |  |
| `position` | number |  |
| `price` | string |  |
| `requireApproval` | boolean |  |
| `requireMembership` | boolean |  |
| `requireMembershipTypes[]` | number |  |
| `value` | object |  |

## Native endpoint

Through the native pretix API, this operation is `GET /organizers/:organizer/events/:event/items/:item/variations/` (base URL `https://pretix.eu/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-item-variations.md) for the provider-specific parameters and requirements.

