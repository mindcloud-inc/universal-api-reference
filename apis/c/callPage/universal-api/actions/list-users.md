# CallPage: List Users

Retrieves all available users from CallPage.

```
POST https://connect.mindcloud.co/v2/universal/apps/callPage/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CallPage `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callPage/actions/list-users/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/callPage/actions/list-users/run', {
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
      "activatedAt": "string",
      "avatar": {},
      "callerId": {
        "activatedAt": {},
        "id": 1,
        "updatedAt": "string"
      },
      "email": "ava@example.com",
      "id": 1,
      "lastOnline": {},
      "name": "Ava Chen",
      "parentId": {},
      "role": {
        "slug": "string"
      },
      "tel": "string",
      "telExtension": {},
      "telFormatted": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activatedAt` | string |  |
| `avatar` | object |  |
| `callerId.activatedAt` | object |  |
| `callerId.id` | number |  |
| `callerId.updatedAt` | string |  |
| `email` | string |  |
| `id` | number |  |
| `lastOnline` | object |  |
| `name` | string |  |
| `parentId` | object |  |
| `role.slug` | string |  |
| `tel` | string |  |
| `telExtension` | object |  |
| `telFormatted` | string |  |

## Native endpoint

Through the native CallPage API, this operation is `GET /users/all` (base URL `https://core.callpage.io/api/v1/external`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

