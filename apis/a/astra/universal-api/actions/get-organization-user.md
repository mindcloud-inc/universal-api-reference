# Astra: Get Organization User

Retrieves one organization user from Astra.

```
POST https://connect.mindcloud.co/v2/universal/apps/astra/actions/get-organization-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Astra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/astra/actions/get-organization-user/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/astra/actions/get-organization-user/run', {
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
| `userId` | string | yes | The Astra organization user ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Email": "ava@example.com",
      "Roles": [
        {}
      ],
      "Status": "string",
      "UserID": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Email` | string | The user email address. |
| `Roles` | array<object> | Roles assigned to the user. |
| `Status` | string | The user status. |
| `UserID` | string | The Astra user ID. |

## Native endpoint

Through the native Astra API, this operation is `GET /v2/organizations/users/:userId` (base URL `https://api.astra.datastax.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization-user.md) for the provider-specific parameters and requirements.

