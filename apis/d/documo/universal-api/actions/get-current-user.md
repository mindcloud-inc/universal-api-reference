# Documo: Get Current User

Retrieves current user details from Documo.

```
POST https://connect.mindcloud.co/v2/universal/apps/documo/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Documo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documo/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/documo/actions/get-current-user/run', {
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
      "account": {
        "accountName": "Ava Chen",
        "accountType": "string",
        "allowApi": true
      },
      "email": "ava@example.com",
      "firstName": "Ava",
      "lastName": "Chen",
      "phoneVerified": true,
      "timezone": "string",
      "userRole": "string",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account.accountName` | string |  |
| `account.accountType` | string |  |
| `account.allowApi` | boolean |  |
| `email` | string |  |
| `firstName` | string |  |
| `lastName` | string |  |
| `phoneVerified` | boolean |  |
| `timezone` | string |  |
| `userRole` | string |  |
| `uuid` | string |  |

## Native endpoint

Through the native Documo API, this operation is `GET /v1/me` (base URL `https://api.documo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

