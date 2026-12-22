# Cloud 66: Create Database

Creates a database in your Cloud 66 account.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloud66/actions/create-database/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloud 66 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloud66/actions/create-database/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "stackId": "string",
    "serverGroupId": "string",
    "databaseName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloud66/actions/create-database/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "stackId": "string",
      "serverGroupId": "string",
      "databaseName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `stackId` | string | yes | Stack ID |
| `serverGroupId` | string | yes | Server group ID |
| `databaseName` | string | yes | Name for the new database |
| `databaseUserIds[]` | array<string> | no | Database user UIDs to grant access to |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Cloud 66 API returns.

## Native endpoint

Through the native Cloud 66 API, this operation is `POST /stacks/:stack_id/server_groups/:server_group_id/databases` (base URL `https://app.cloud66.com/api/3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-database.md) for the provider-specific parameters and requirements.

