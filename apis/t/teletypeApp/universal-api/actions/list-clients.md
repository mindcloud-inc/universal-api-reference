# Teletype App: List Clients

Retrieves all clients from Teletype App.

```
POST https://connect.mindcloud.co/v2/universal/apps/teletypeApp/actions/list-clients/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Teletype App `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teletypeApp/actions/list-clients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teletypeApp/actions/list-clients/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "averageRate": 1,
      "banned": true,
      "emailIsLocked": true,
      "id": "string",
      "isOnline": true,
      "lastOnlineAt": "2026-05-07T12:00:00.000Z",
      "phoneIsLocked": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `averageRate` | number |  |
| `banned` | boolean |  |
| `emailIsLocked` | boolean |  |
| `id` | string |  |
| `isOnline` | boolean |  |
| `lastOnlineAt` | date |  |
| `phoneIsLocked` | boolean |  |

## Native endpoint

Through the native Teletype App API, this operation is `GET /clients` (base URL `https://api.teletype.app/public/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-clients.md) for the provider-specific parameters and requirements.

