# Flexopus: List Events

Retrieves a list of events from Flexopus.

```
POST https://connect.mindcloud.co/v2/universal/apps/flexopus/actions/list-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Flexopus `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flexopus/actions/list-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "2026-05-07T12:00:00.000Z",
    "to": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flexopus/actions/list-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "2026-05-07T12:00:00.000Z",
      "to": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | date | yes | Start of the event window as an ISO timestamp. |
| `to` | date | yes | End of the event window as an ISO timestamp. |
| `buildingId` | number | no | Identifier of the building to show events for. |
| `locationId` | number | no | Identifier of the location to show events for. |
| `bookableId` | number | no | Identifier of the bookable to show events for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "attendees": [
            {
              "email": "ava@example.com",
              "id": 1,
              "name": "Ava Chen",
              "role": 1,
              "status": 1
            }
          ],
          "bookables": [
            {
              "capacity": 1,
              "id": 1,
              "integration_email": "ava@example.com",
              "name": "Ava Chen",
              "tags": [
                "string"
              ]
            }
          ],
          "classification": 1,
          "description": "string",
          "from": "2026-05-07T12:00:00.000Z",
          "from_timezone": "string",
          "id": 1,
          "name": "Ava Chen",
          "organizer": {
            "name": "Ava Chen"
          },
          "status": 1,
          "to": "2026-05-07T12:00:00.000Z",
          "to_timezone": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `data[].attendees` | array<object> |  |
| `data[].attendees[].email` | string |  |
| `data[].attendees[].id` | number |  |
| `data[].attendees[].name` | string |  |
| `data[].attendees[].role` | number |  |
| `data[].attendees[].status` | number |  |
| `data[].bookables` | array<object> |  |
| `data[].bookables[].capacity` | number |  |
| `data[].bookables[].id` | number |  |
| `data[].bookables[].integration_email` | string |  |
| `data[].bookables[].name` | string |  |
| `data[].bookables[].tags` | array<string> |  |
| `data[].classification` | number |  |
| `data[].description` | string |  |
| `data[].from` | date |  |
| `data[].from_timezone` | string |  |
| `data[].id` | number |  |
| `data[].name` | string |  |
| `data[].organizer` | object |  |
| `data[].organizer.name` | string |  |
| `data[].status` | number |  |
| `data[].to` | date |  |
| `data[].to_timezone` | string |  |

## Native endpoint

Through the native Flexopus API, this operation is `GET /events` (base URL `{{credentials.tenantBaseUrl}}/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-events.md) for the provider-specific parameters and requirements.

