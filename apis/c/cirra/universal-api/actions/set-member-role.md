# Cirra: Set Member Role

Updates a Cirra member role by user ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/cirra/actions/set-member-role/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cirra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cirra/actions/set-member-role/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "string",
    "roleId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cirra/actions/set-member-role/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "string",
      "roleId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | list | yes |  |
| `roleId` | list | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "companyId": "string",
      "isAdmin": true,
      "roleId": "string",
      "user": {
        "email": "ava@example.com",
        "isPending": true,
        "name": "Ava Chen"
      },
      "userId": "string",
      "workflowCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companyId` | string |  |
| `isAdmin` | boolean |  |
| `roleId` | string |  |
| `user.email` | string |  |
| `user.isPending` | boolean |  |
| `user.name` | string |  |
| `userId` | string |  |
| `workflowCount` | number |  |

## Native endpoint

Through the native Cirra API, this operation is `PUT /v1/members/:userId` (base URL `http://api-public:9801`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/set-member-role.md) for the provider-specific parameters and requirements.

