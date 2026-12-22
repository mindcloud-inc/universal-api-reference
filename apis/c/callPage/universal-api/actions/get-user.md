# CallPage: Get User

Retrieves a single user from CallPage.

```
POST https://connect.mindcloud.co/v2/universal/apps/callPage/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CallPage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callPage/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/callPage/actions/get-user/run', {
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
| `id` | number | no |  |
| `email` | string | no |  |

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
      "parentId": 1,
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
| `parentId` | number |  |
| `role.slug` | string |  |
| `tel` | string |  |
| `telExtension` | object |  |
| `telFormatted` | string |  |

## Native endpoint

Through the native CallPage API, this operation is `GET /users/get` (base URL `https://core.callpage.io/api/v1/external`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

