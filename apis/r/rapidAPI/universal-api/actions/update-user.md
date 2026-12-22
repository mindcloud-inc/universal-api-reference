# RapidAPI: Update User

Updates an existing user in RapidAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/rapidAPI/actions/update-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RapidAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rapidAPI/actions/update-user/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rapidAPI/actions/update-user/run', {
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
| `userId` | string | yes | RapidAPI user ID to update. |
| `email` | string | no | Updated email address. |
| `name` | string | no | Updated display name. |
| `username` | string | no | Updated username. |
| `password` | string | no | Updated password. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native RapidAPI API returns.

## Native endpoint

Through the native RapidAPI API, this operation is `PUT /users/{userId}` (base URL `{{credentials.baseUrlRest}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-user.md) for the provider-specific parameters and requirements.

