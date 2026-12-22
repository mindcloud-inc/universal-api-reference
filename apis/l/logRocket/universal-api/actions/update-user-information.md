# LogRocket: Update User Information



```
POST https://connect.mindcloud.co/v2/universal/apps/logRocket/actions/update-user-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LogRocket `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/logRocket/actions/update-user-information/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/logRocket/actions/update-user-information/run', {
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
| `userId` | string | yes | The LogRocket user ID to create or update. |
| `name` | string | no | Optional user name. LogRocket allows up to 1024 characters. |
| `email` | string | no | Optional user email. LogRocket allows up to 1024 characters. Example: `user@example.com`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `timestamp` | number | no | Optional Unix timestamp in milliseconds for the submitted user data. |
| `traits` | object | no | Optional object of user trait names and values. Example: `[object Object]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "name": "Ava Chen",
      "traits": {},
      "userID": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string | User email |
| `name` | string | User name |
| `traits` | object | Stored user traits |
| `userID` | string | LogRocket user ID |

## Native endpoint

Through the native LogRocket API, this operation is `PUT /orgs/:orgId/apps/:projectId/users/:userId` (base URL `https://api.logrocket.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-user-information.md) for the provider-specific parameters and requirements.

