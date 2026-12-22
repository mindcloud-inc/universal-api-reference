# pretix: Get Sub Event

Retrieves a sub-event from pretix.

```
POST https://connect.mindcloud.co/v2/universal/apps/pretix/actions/get-sub-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a pretix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pretix/actions/get-sub-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizer": "string",
    "event": "string",
    "subevent": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pretix/actions/get-sub-event/run', {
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
      "subevent": "string"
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
| `subevent` | string | yes | pretix sub-event ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "dateAdmission": "string",
      "dateFrom": "string",
      "dateTo": "string",
      "event": "string",
      "frontpageText": {},
      "geoLat": 1,
      "geoLon": 1,
      "id": 1,
      "isPublic": true,
      "location": {},
      "name": {},
      "presaleEnd": "string",
      "presaleStart": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `dateAdmission` | string |  |
| `dateFrom` | string |  |
| `dateTo` | string |  |
| `event` | string |  |
| `frontpageText` | object |  |
| `geoLat` | number |  |
| `geoLon` | number |  |
| `id` | number |  |
| `isPublic` | boolean |  |
| `location` | object |  |
| `name` | object |  |
| `presaleEnd` | string |  |
| `presaleStart` | string |  |

## Native endpoint

Through the native pretix API, this operation is `GET /organizers/:organizer/events/:event/subevents/:subevent/` (base URL `https://pretix.eu/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sub-event.md) for the provider-specific parameters and requirements.

