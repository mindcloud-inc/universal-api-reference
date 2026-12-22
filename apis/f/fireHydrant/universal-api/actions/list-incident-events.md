# FireHydrant: List Incident Events

Retrieves incident events from FireHydrant.

```
POST https://connect.mindcloud.co/v2/universal/apps/fireHydrant/actions/list-incident-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FireHydrant `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fireHydrant/actions/list-incident-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "incidentId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fireHydrant/actions/list-incident-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "incidentId": "string"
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
| `incidentId` | string | yes | The FireHydrant incident ID. |
| `types` | string | no | Filter event types. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "author": {},
          "context": "string",
          "conversations": [
            {}
          ],
          "data": {},
          "id": "string",
          "incidentId": "string",
          "occurredAt": "2026-05-07T12:00:00.000Z",
          "type": "string",
          "visibility": "string",
          "votes": {}
        }
      ],
      "pagination": {
        "count": 1,
        "items": 1,
        "last": 1,
        "page": 1,
        "pages": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].author` | object |  |
| `data[].context` | string |  |
| `data[].conversations` | array<object> |  |
| `data[].data` | object |  |
| `data[].id` | string |  |
| `data[].incidentId` | string |  |
| `data[].occurredAt` | date |  |
| `data[].type` | string |  |
| `data[].visibility` | string |  |
| `data[].votes` | object |  |
| `pagination.count` | number |  |
| `pagination.items` | number |  |
| `pagination.last` | number |  |
| `pagination.page` | number |  |
| `pagination.pages` | number |  |

## Native endpoint

Through the native FireHydrant API, this operation is `GET /incidents/:incident_id/events` (base URL `https://api.firehydrant.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-incident-events.md) for the provider-specific parameters and requirements.

