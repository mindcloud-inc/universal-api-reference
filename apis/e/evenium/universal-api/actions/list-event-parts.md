# Evenium: List Event Parts

Retrieves event parts from Evenium.

```
POST https://connect.mindcloud.co/v2/universal/apps/evenium/actions/list-event-parts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Evenium `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evenium/actions/list-event-parts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/evenium/actions/list-event-parts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eventId": 1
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
| `eventId` | number | yes | The Evenium event ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "displayInProgram": true,
      "displayTitle": "string",
      "endDate": "2026-05-07T12:00:00.000Z",
      "eventId": 1,
      "fields": [
        {}
      ],
      "id": 1,
      "lastUpdate": "2026-05-07T12:00:00.000Z",
      "location": {},
      "nature": "string",
      "startDate": "2026-05-07T12:00:00.000Z",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string | Event part code. |
| `displayInProgram` | boolean | Whether the event part is visible in the program. |
| `displayTitle` | string | Event part display title. |
| `endDate` | date | Event part end timestamp. |
| `eventId` | number | Parent event ID. |
| `fields` | array<object> | Additional event part fields. |
| `id` | number | Event part ID. |
| `lastUpdate` | date | Last modification timestamp. |
| `location` | object | Event part location object. |
| `nature` | string | Event part nature. |
| `startDate` | date | Event part start timestamp. |
| `title` | string | Event part title. |

## Native endpoint

Through the native Evenium API, this operation is `GET /events/:eventId/eventParts` (base URL `https://evenium.com/api/1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-event-parts.md) for the provider-specific parameters and requirements.

