# Ticketmaster: Get Venue

Retrieves details for a specific venue from Ticketmaster.

```
POST https://connect.mindcloud.co/v2/universal/apps/ticketmaster/actions/get-venue/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ticketmaster `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ticketmaster/actions/get-venue/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ticketmaster/actions/get-venue/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The unique identifier for the venue. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accessibleSeatingDetail": "string",
      "address": {},
      "city": {},
      "country": {},
      "generalInfo": {},
      "id": "string",
      "images": [
        {}
      ],
      "locale": "string",
      "location": {},
      "name": "Ava Chen",
      "parkingDetail": "string",
      "postalCode": "string",
      "state": {},
      "timezone": "string",
      "type": "string",
      "upcomingEvents": {},
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessibleSeatingDetail` | string |  |
| `address` | object |  |
| `city` | object |  |
| `country` | object |  |
| `generalInfo` | object |  |
| `id` | string |  |
| `images` | array<object> |  |
| `locale` | string |  |
| `location` | object |  |
| `name` | string |  |
| `parkingDetail` | string |  |
| `postalCode` | string |  |
| `state` | object |  |
| `timezone` | string |  |
| `type` | string |  |
| `upcomingEvents` | object |  |
| `url` | string |  |

## Native endpoint

Through the native Ticketmaster API, this operation is `GET /discovery/v2/venues/:id` (base URL `https://app.ticketmaster.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-venue.md) for the provider-specific parameters and requirements.

