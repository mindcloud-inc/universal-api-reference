# Zammad: List Tickets

Retrieves tickets from Zammad.

```
POST https://connect.mindcloud.co/v2/universal/apps/zammad/actions/list-tickets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zammad `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zammad/actions/list-tickets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zammad/actions/list-tickets/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "articleCount": 1,
      "checklistId": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "customerId": 1,
      "groupId": 1,
      "id": 1,
      "number": "string",
      "ownerId": 1,
      "priorityId": 1,
      "stateId": 1,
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
| `articleCount` | number |  |
| `checklistId` | number |  |
| `createdAt` | date |  |
| `customerId` | number |  |
| `groupId` | number |  |
| `id` | number |  |
| `number` | string |  |
| `ownerId` | number |  |
| `priorityId` | number |  |
| `stateId` | number |  |
| `title` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Zammad API, this operation is `GET /tickets` (base URL `{{credentials.baseUrl}}/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-tickets.md) for the provider-specific parameters and requirements.

