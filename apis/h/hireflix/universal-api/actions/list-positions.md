# Hireflix: List Positions

Retrieves positions from Hireflix.

```
POST https://connect.mindcloud.co/v2/universal/apps/hireflix/actions/list-positions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hireflix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hireflix/actions/list-positions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hireflix/actions/list-positions/run', {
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
      "active": true,
      "archived": 1,
      "createdAt": 1,
      "description": "string",
      "expires": 1,
      "id": "string",
      "language": "string",
      "location": "string",
      "name": "Ava Chen",
      "ownerId": "string",
      "public": true,
      "retakes": 1,
      "timeToAnswer": 1,
      "timeToThink": 1,
      "updatedAt": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `archived` | number |  |
| `createdAt` | number |  |
| `description` | string |  |
| `expires` | number |  |
| `id` | string |  |
| `language` | string |  |
| `location` | string |  |
| `name` | string |  |
| `ownerId` | string |  |
| `public` | boolean |  |
| `retakes` | number |  |
| `timeToAnswer` | number |  |
| `timeToThink` | number |  |
| `updatedAt` | number |  |

## Native endpoint

Through the native Hireflix API, this operation is `POST me` (base URL `https://api.hireflix.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-positions.md) for the provider-specific parameters and requirements.

