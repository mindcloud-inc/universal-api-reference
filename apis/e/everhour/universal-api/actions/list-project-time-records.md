# Everhour: List Project Time Records

Retrieves time records for a project from Everhour.

```
POST https://connect.mindcloud.co/v2/universal/apps/everhour/actions/list-project-time-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Everhour `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/everhour/actions/list-project-time-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/everhour/actions/list-project-time-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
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
| `from` | string | no | Start date for the time range. |
| `limit` | number | no | Maximum number of records to return. |
| `page` | number | no | Page number to return. |
| `projectId` | string | yes | Everhour project ID. |
| `to` | string | no | End date for the time range. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "comment": "string",
      "date": "2026-05-07T12:00:00.000Z",
      "history": [
        {}
      ],
      "id": 1,
      "isInvoiced": true,
      "isLocked": true,
      "task": {},
      "time": 1,
      "user": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `comment` | string |  |
| `date` | date |  |
| `history` | array<object> |  |
| `id` | number |  |
| `isInvoiced` | boolean |  |
| `isLocked` | boolean |  |
| `task` | object |  |
| `time` | number |  |
| `user` | number |  |

## Native endpoint

Through the native Everhour API, this operation is `GET /projects/:projectId/time` (base URL `https://api.everhour.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-project-time-records.md) for the provider-specific parameters and requirements.

