# Moco: List Users



```
POST https://connect.mindcloud.co/v2/universal/apps/moco/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Moco `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moco/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moco/actions/list-users/run', {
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
| `customProperties` | object | no |  |
| `email` | string | no |  |
| `ids` | string | no |  |
| `includeArchived` | boolean | no |  |
| `tags` | string | no |  |
| `updatedAfter` | date | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "avatarUrl": {},
      "birthday": {},
      "createdAt": "string",
      "customProperties": {},
      "email": "ava@example.com",
      "extern": true,
      "firstname": "Ava",
      "homeAddress": "string",
      "iban": {},
      "id": 1,
      "info": "string",
      "lastname": "Chen",
      "mobilePhone": "string",
      "role": {
        "id": 1,
        "name": "Ava Chen"
      },
      "tags": [
        [
          "string"
        ]
      ],
      "unit": {
        "id": 1,
        "name": "Ava Chen"
      },
      "updatedAt": "string",
      "workPhone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `avatarUrl` | object |  |
| `birthday` | object |  |
| `createdAt` | string |  |
| `customProperties` | object |  |
| `email` | string |  |
| `extern` | boolean |  |
| `firstname` | string |  |
| `homeAddress` | string |  |
| `iban` | object |  |
| `id` | number |  |
| `info` | string |  |
| `lastname` | string |  |
| `mobilePhone` | string |  |
| `role` | object |  |
| `role.id` | number |  |
| `role.name` | string |  |
| `tags[]` | array<string> |  |
| `unit` | object |  |
| `unit.id` | number |  |
| `unit.name` | string |  |
| `updatedAt` | string |  |
| `workPhone` | string |  |

## Native endpoint

Through the native Moco API, this operation is `GET /users` (base URL `https://{{credentials.domain}}.mocoapp.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

