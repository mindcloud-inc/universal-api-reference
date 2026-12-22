# ActivityInfo: Get Database Tree

Retrieves a database tree from ActivityInfo.

```
POST https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/get-database-tree/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ActivityInfo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/get-database-tree/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/get-database-tree/run', {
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
      "databaseId": "string",
      "description": "string",
      "grants": [
        {}
      ],
      "label": "string",
      "ownerRef": {},
      "resources": [
        {}
      ],
      "roles": [
        {}
      ],
      "userId": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `databaseId` | string | Database ID. |
| `description` | string | Database description. |
| `grants` | array<object> | Permission grants. |
| `label` | string | Database label. |
| `ownerRef` | object | Owner reference. |
| `resources` | array<object> | Folders, forms, reports, and subforms. |
| `roles` | array<object> | Database roles. |
| `userId` | string | Requesting user ID. |
| `version` | string | Database tree version. |

## Native endpoint

Through the native ActivityInfo API, this operation is `GET /resources/databases/:databaseId` (base URL `https://www.activityinfo.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-database-tree.md) for the provider-specific parameters and requirements.

