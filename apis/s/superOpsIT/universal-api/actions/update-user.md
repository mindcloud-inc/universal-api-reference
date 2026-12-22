# SuperOps IT: Update User



```
POST https://connect.mindcloud.co/v2/universal/apps/superOpsIT/actions/update-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SuperOps IT `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/superOpsIT/actions/update-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/superOpsIT/actions/update-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | string | yes | The ID of the user to update. |
| `firstName` | string | no | The first name of the user. |
| `lastName` | string | no | The last name of the user. |
| `email` | string | no | The email address used for login. |
| `contactNumber` | string | no | The contact number of the user. |
| `roleId` | string | no | The application role ID to assign to the user. |
| `reportingManagerUserId` | string | no | The user ID of the reporting manager. |
| `departmentId` | string | no | The department ID for the user. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "updateUser": {
        "associations": [
          {
            "site": {
              "id": "string",
              "name": "Ava Chen"
            }
          }
        ],
        "contactNumber": "string",
        "email": "ava@example.com",
        "firstName": "Ava",
        "lastName": "Chen",
        "name": "Ava Chen",
        "roles": [
          {
            "name": "Ava Chen",
            "roleId": "string",
            "roleType": {
              "type": "string"
            }
          }
        ],
        "userId": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `updateUser.associations[].site.id` | string |  |
| `updateUser.associations[].site.name` | string |  |
| `updateUser.contactNumber` | string |  |
| `updateUser.email` | string |  |
| `updateUser.firstName` | string |  |
| `updateUser.lastName` | string |  |
| `updateUser.name` | string |  |
| `updateUser.roles[].name` | string |  |
| `updateUser.roles[].roleId` | string |  |
| `updateUser.roles[].roleType.type` | string |  |
| `updateUser.userId` | string |  |

## Native endpoint

Through the native SuperOps IT API, this operation is `POST /it` (base URL `https://api.superops.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-user.md) for the provider-specific parameters and requirements.

