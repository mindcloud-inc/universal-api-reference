# Productlane: Update User Role

Updates a user's role in Productlane.

```
POST https://connect.mindcloud.co/v2/universal/apps/productlane/actions/update-user-role/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Productlane `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productlane/actions/update-user-role/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "membershipId": "membership-id",
    "role": "USER"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/productlane/actions/update-user-role/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "membershipId": "membership-id",
      "role": "USER"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `membershipId` | string | yes | Workspace membership ID to change. Example: `membership-id`. |
| `role` | string | yes | New role for the membership. Example: `USER`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Productlane API returns.

## Native endpoint

Through the native Productlane API, this operation is `PATCH /users/role` (base URL `https://productlane.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-user-role.md) for the provider-specific parameters and requirements.

