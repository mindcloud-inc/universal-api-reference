# pretix: List Quotas

Retrieves quotas from a pretix event.

```
POST https://connect.mindcloud.co/v2/universal/apps/pretix/actions/list-quotas/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a pretix `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pretix/actions/list-quotas/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pretix/actions/list-quotas/run', {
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
| `organizer` | string | yes | pretix organizer slug. |
| `event` | string | yes | pretix event slug. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "available": true,
      "availableNumber": 1,
      "closed": true,
      "closeWhenSoldOut": true,
      "id": 1,
      "ignoreForEventAvailability": true,
      "items": [
        1
      ],
      "name": "Ava Chen",
      "releaseAfterExit": true,
      "size": 1,
      "subevent": 1,
      "variations": [
        1
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `available` | boolean |  |
| `availableNumber` | number |  |
| `closed` | boolean |  |
| `closeWhenSoldOut` | boolean |  |
| `id` | number |  |
| `ignoreForEventAvailability` | boolean |  |
| `items[]` | number |  |
| `name` | string |  |
| `releaseAfterExit` | boolean |  |
| `size` | number |  |
| `subevent` | number |  |
| `variations[]` | number |  |

## Native endpoint

Through the native pretix API, this operation is `GET /organizers/:organizer/events/:event/quotas/` (base URL `https://pretix.eu/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-quotas.md) for the provider-specific parameters and requirements.

