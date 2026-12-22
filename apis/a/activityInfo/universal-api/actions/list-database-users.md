# ActivityInfo: List Database Users

Retrieves users for a specific ActivityInfo database.

```
POST https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/list-database-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ActivityInfo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/list-database-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "databaseId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/list-database-users/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "databaseId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `databaseId` | string | yes | ActivityInfo database ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activationStatus": "string",
      "databaseId": "string",
      "email": "ava@example.com",
      "name": "Ava Chen",
      "role": {},
      "userId": "string",
      "userLicenseType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activationStatus` | string | Account activation status. |
| `databaseId` | string | Database ID. |
| `email` | string | User email. |
| `name` | string | User name. |
| `role` | object | Assigned role. |
| `userId` | string | User ID. |
| `userLicenseType` | string | Required license type. |

## Native endpoint

Through the native ActivityInfo API, this operation is `GET /resources/databases/:databaseId/users` (base URL `https://www.activityinfo.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-database-users.md) for the provider-specific parameters and requirements.

