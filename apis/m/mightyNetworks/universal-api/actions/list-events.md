# Mighty Networks: List Events

Retrieves events from a Mighty Networks network.

```
POST https://connect.mindcloud.co/v2/universal/apps/mightyNetworks/actions/list-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mighty Networks `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mightyNetworks/actions/list-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "networkId": "{{credentials.networkId}}"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mightyNetworks/actions/list-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "networkId": "{{credentials.networkId}}"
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
| `networkId` | string | yes | The Mighty Networks network ID or subdomain for the request path. Default: `{{credentials.networkId}}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "creator": {
        "admin": true,
        "createdAt": "2026-05-07T12:00:00.000Z",
        "email": "ava@example.com",
        "id": 1,
        "name": "Ava Chen",
        "shortBio": "string",
        "updatedAt": "2026-05-07T12:00:00.000Z"
      },
      "description": "string",
      "endsAt": "2026-05-07T12:00:00.000Z",
      "eventType": "string",
      "frequency": "string",
      "id": 1,
      "images": [
        "string"
      ],
      "interval": 1,
      "link": "https://example.com",
      "location": "string",
      "permalink": "https://example.com",
      "postInFeed": true,
      "postType": "string",
      "recurrenceRule": "string",
      "restrictedEvent": true,
      "rsvpClosed": true,
      "rsvpEnabled": true,
      "startsAt": "2026-05-07T12:00:00.000Z",
      "timeZone": "string",
      "title": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `creator` | object |  |
| `creator.admin` | boolean |  |
| `creator.createdAt` | date |  |
| `creator.email` | string |  |
| `creator.id` | number |  |
| `creator.name` | string |  |
| `creator.shortBio` | string |  |
| `creator.updatedAt` | date |  |
| `description` | string |  |
| `endsAt` | date |  |
| `eventType` | string |  |
| `frequency` | string |  |
| `id` | number |  |
| `images` | array<string> |  |
| `interval` | number |  |
| `link` | string |  |
| `location` | string |  |
| `permalink` | string |  |
| `postInFeed` | boolean |  |
| `postType` | string |  |
| `recurrenceRule` | string |  |
| `restrictedEvent` | boolean |  |
| `rsvpClosed` | boolean |  |
| `rsvpEnabled` | boolean |  |
| `startsAt` | date |  |
| `timeZone` | string |  |
| `title` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Mighty Networks API, this operation is `GET /networks/:network_id/events` (base URL `https://api.mn.co/admin/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-events.md) for the provider-specific parameters and requirements.

