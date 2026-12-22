# Knack: Update User Roles On Account



```
POST https://connect.mindcloud.co/v2/universal/apps/knack/actions/update-user-roles-on-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Knack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/knack/actions/update-user-roles-on-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "objectKey": "string",
    "recordId": "string",
    "userRolesFieldKey": "field_5",
    "userRoleProfileKeys[]": "profile_4"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/knack/actions/update-user-roles-on-account/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "objectKey": "string",
      "recordId": "string",
      "userRolesFieldKey": "field_5",
      "userRoleProfileKeys[]": "profile_4"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `objectKey` | string | yes | User object key, such as object_1. |
| `recordId` | string | yes | User account record ID to update. |
| `userRolesFieldKey` | string | yes | Target Knack user roles field key, such as field_5. Example: `field_5`. |
| `userRoleProfileKeys[]` | array<string> | yes | One or more Knack profile IDs to assign, such as profile_4. Example: `profile_4`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Knack API returns.

## Native endpoint

Through the native Knack API, this operation is `PUT /objects/:object_key/records/:record_id` (base URL `https://api.knack.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-user-roles-on-account.md) for the provider-specific parameters and requirements.

