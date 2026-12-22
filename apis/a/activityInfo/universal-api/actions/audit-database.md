# ActivityInfo: Audit Database

Retrieves audit entries for an ActivityInfo database.

```
POST https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/audit-database/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ActivityInfo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/audit-database/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "databaseId": "string",
    "typeFilter[]": [
      "string"
    ],
    "startTime": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/audit-database/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "databaseId": "string",
      "typeFilter[]": ["string"],
      "startTime": 1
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
| `typeFilter[]` | array<string> | yes | Audit event resource types to include. |
| `startTime` | number | yes | Start time in milliseconds since epoch. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actionDescription": "string",
      "description": "string",
      "resourceId": "string",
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
| `description` | string | Audit event description. |
| `resourceId` | string | Affected resource ID. |
| `time` | number | Audit event time. |
| `type` | string | Audit event type. |
| `userRef` | object | User responsible for the event. |

## Native endpoint

Through the native ActivityInfo API, this operation is `POST /resources/databases/:databaseId/audit` (base URL `https://www.activityinfo.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/audit-database.md) for the provider-specific parameters and requirements.

