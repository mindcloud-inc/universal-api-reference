# Convert: List Access Roles

Retrieves available access roles from Convert.

```
POST https://connect.mindcloud.co/v2/universal/apps/convert/actions/get-access-roles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Convert `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/convert/actions/get-access-roles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/convert/actions/get-access-roles/run', {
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
      "name": "Ava Chen",
      "permissions": {
        "account": {
          "manage_api_keys": true
        },
        "audience": {
          "view": true
        },
        "experience": {
          "add": true,
          "edit": true,
          "view": true
        },
        "location": {
          "view": true
        },
        "project": {
          "add": true,
          "delete": true,
          "edit": true,
          "view": true
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `name` | string |  |
| `permissions.account.manage_api_keys` | boolean |  |
| `permissions.audience.view` | boolean |  |
| `permissions.experience.add` | boolean |  |
| `permissions.experience.edit` | boolean |  |
| `permissions.experience.view` | boolean |  |
| `permissions.location.view` | boolean |  |
| `permissions.project.add` | boolean |  |
| `permissions.project.delete` | boolean |  |
| `permissions.project.edit` | boolean |  |
| `permissions.project.view` | boolean |  |

## Native endpoint

Through the native Convert API, this operation is `GET /access-roles` (base URL `https://api.convert.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-access-roles.md) for the provider-specific parameters and requirements.

