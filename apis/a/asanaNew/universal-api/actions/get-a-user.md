# Asana: Get a user

Retrieves a user from Asana.

```
POST https://connect.mindcloud.co/v2/universal/apps/asanaNew/actions/get-a-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Asana `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/asanaNew/actions/get-a-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userGid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/asanaNew/actions/get-a-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userGid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `optFields[]` | array<string> | no |  |
| `userGid` | string | yes | Path parameter: user_gid |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "gid": "string",
      "name": "Ava Chen",
      "photo": {},
      "resourceType": "string",
      "workspaces": [
        {
          "gid": "string",
          "name": "Ava Chen",
          "resourceType": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `gid` | string |  |
| `name` | string |  |
| `photo` | object |  |
| `resourceType` | string |  |
| `workspaces[].gid` | string |  |
| `workspaces[].name` | string |  |
| `workspaces[].resourceType` | string |  |

## Native endpoint

Through the native Asana API, this operation is `GET users/:user_gid` (base URL `https://app.asana.com/api/1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-a-user.md) for the provider-specific parameters and requirements.

