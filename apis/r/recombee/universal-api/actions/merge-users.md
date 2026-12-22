# Recombee: Merge Users

Merges one user into another in Recombee.

```
POST https://connect.mindcloud.co/v2/universal/apps/recombee/actions/merge-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Recombee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recombee/actions/merge-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sourceUserId": "user-source",
    "targetUserId": "user-target"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recombee/actions/merge-users/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sourceUserId": "user-source",
      "targetUserId": "user-target"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cascadeCreate` | string | no |  |
| `sourceUserId` | string | yes | Example: `user-source`. |
| `targetUserId` | string | yes | Example: `user-target`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Recombee API returns.

## Native endpoint

Through the native Recombee API, this operation is `PUT /users/:targetUserId/merge/:sourceUserId` (base URL `https://rapi.recombee.com/{{credentials.databaseId}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/merge-users.md) for the provider-specific parameters and requirements.

