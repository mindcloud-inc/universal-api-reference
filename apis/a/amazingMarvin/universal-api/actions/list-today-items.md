# Amazing Marvin: List Today Items

Retrieves today's scheduled items from Amazing Marvin.

```
POST https://connect.mindcloud.co/v2/universal/apps/amazingMarvin/actions/list-today-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Amazing Marvin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/amazingMarvin/actions/list-today-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/amazingMarvin/actions/list-today-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `date` | string | no | Date in YYYY-MM-DD format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "day": "2026-05-07T12:00:00.000Z",
      "db": "string",
      "done": true,
      "dueDate": "2026-05-07T12:00:00.000Z",
      "fieldUpdates": {
        "dueDate": "2026-05-07T12:00:00.000Z"
      },
      "firstScheduled": "2026-05-07T12:00:00.000Z",
      "note": "string",
      "onboard": true,
      "parentId": "string",
      "rank": 1,
      "timeEstimate": 1,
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
| `day` | date |  |
| `db` | string |  |
| `done` | boolean |  |
| `dueDate` | date |  |
| `fieldUpdates.dueDate` | date |  |
| `firstScheduled` | date |  |
| `note` | string |  |
| `onboard` | boolean |  |
| `parentId` | string |  |
| `rank` | number |  |
| `timeEstimate` | number |  |
| `title` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Amazing Marvin API, this operation is `GET /todayItems` (base URL `https://serv.amazingmarvin.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-today-items.md) for the provider-specific parameters and requirements.

