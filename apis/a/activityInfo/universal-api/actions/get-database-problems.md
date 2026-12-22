# ActivityInfo: Get Database Problems

Retrieves reported database problems from ActivityInfo.

```
POST https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/get-database-problems/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ActivityInfo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/get-database-problems/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "databaseId": "string",
    "typeFilter[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/get-database-problems/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "databaseId": "string",
      "typeFilter[]": ["string"]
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
| `typeFilter[]` | array<string> | yes | Problem types to include. |
| `statusFilter` | string | no | Problem status to include. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actionDescription": "string",
      "description": "string",
      "formId": "string",
      "formLabel": "string",
      "id": "string",
      "status": "string",
      "time": 1,
      "type": "string",
      "userRef": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actionDescription` | string | Action description. |
| `description` | string | Problem description. |
| `formId` | string | Form ID. |
| `formLabel` | string | Form label. |
| `id` | string | Problem ID. |
| `status` | string | Problem status. |
| `time` | number | Problem time. |
| `type` | string | Problem type. |
| `userRef` | object | User reference. |

## Native endpoint

Through the native ActivityInfo API, this operation is `POST /resources/databases/:databaseId/problems` (base URL `https://www.activityinfo.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-database-problems.md) for the provider-specific parameters and requirements.

