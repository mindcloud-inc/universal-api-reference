# eSign Genie: Create User

Creates a new user in eSign Genie.

```
POST https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/create-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eSign Genie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/create-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eSignGenie/actions/create-user/run', {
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
      "message": "string",
      "result": "string",
      "user": {
        "active": true,
        "companyId": 1,
        "emailId": "ava@example.com",
        "firstName": "Ava",
        "lastName": "Chen",
        "partyId": 1,
        "userRole": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `result` | string |  |
| `user.active` | boolean |  |
| `user.companyId` | number |  |
| `user.emailId` | string |  |
| `user.firstName` | string |  |
| `user.lastName` | string |  |
| `user.partyId` | number |  |
| `user.userRole` | string |  |

## Native endpoint

Through the native eSign Genie API, this operation is `POST /users/create` (base URL `https://na1.foxitesign.foxit.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-user.md) for the provider-specific parameters and requirements.

