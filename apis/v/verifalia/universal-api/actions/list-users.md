# Verifalia: List Users

Retrieves users from Verifalia.

```
POST https://connect.mindcloud.co/v2/universal/apps/verifalia/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Verifalia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/verifalia/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/verifalia/actions/list-users/run', {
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
| `sort` | string | no | Sort users by `createdOn`, `-createdOn`, `displayName`, or `-displayName`. |
| `type` | string | no | Filter users by Verifalia type: `Administrator`, `Standard`, or `BrowserApp`. |
| `includeDeleted` | boolean | no | Set to true to include deleted users in the listing. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "displayName": "Ava Chen",
      "id": "string",
      "isActive": true,
      "isDeleted": true,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `displayName` | string | The user's display name. |
| `id` | string | The Verifalia user ID. |
| `isActive` | boolean | Whether the user is active. |
| `isDeleted` | boolean | Whether the user has been deleted. |
| `type` | string | The Verifalia user type. |

## Native endpoint

Through the native Verifalia API, this operation is `GET /users` (base URL `https://api-1.verifalia.com/v2.7`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

