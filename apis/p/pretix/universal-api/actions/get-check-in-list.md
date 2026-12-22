# pretix: Get Check In List

Retrieves a check-in list from pretix.

```
POST https://connect.mindcloud.co/v2/universal/apps/pretix/actions/get-check-in-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a pretix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pretix/actions/get-check-in-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizer": "string",
    "event": "string",
    "list": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pretix/actions/get-check-in-list/run', {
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
      "list": "string"
    }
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
| `list` | string | yes | pretix check-in list ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allowEntryAfterExit": true,
      "allowMultipleEntries": true,
      "allProducts": true,
      "checkinCount": 1,
      "exitAllAt": "string",
      "id": 1,
      "includePending": true,
      "limitProducts": [
        1
      ],
      "name": "Ava Chen",
      "positionCount": 1,
      "rules": {},
      "subevent": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowEntryAfterExit` | boolean |  |
| `allowMultipleEntries` | boolean |  |
| `allProducts` | boolean |  |
| `checkinCount` | number |  |
| `exitAllAt` | string |  |
| `id` | number |  |
| `includePending` | boolean |  |
| `limitProducts[]` | number |  |
| `name` | string |  |
| `positionCount` | number |  |
| `rules` | object |  |
| `subevent` | number |  |

## Native endpoint

Through the native pretix API, this operation is `GET /organizers/:organizer/events/:event/checkinlists/:list/` (base URL `https://pretix.eu/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-check-in-list.md) for the provider-specific parameters and requirements.

