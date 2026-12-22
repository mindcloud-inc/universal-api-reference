# Paymo: List Tasks

Retrieves tasks from Paymo.

```
POST https://connect.mindcloud.co/v2/universal/apps/paymo/actions/list-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paymo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paymo/actions/list-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paymo/actions/list-tasks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `where` | string | no | Optional raw Paymo filtering expression, for example `tasklist_id=7096346`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billable": true,
      "billingType": "string",
      "code": "string",
      "complete": true,
      "createdOn": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "flatBilling": true,
      "id": 1,
      "name": "Ava Chen",
      "priority": 1,
      "projectId": 1,
      "statusId": 1,
      "tasklistId": 1,
      "updatedOn": "2026-05-07T12:00:00.000Z",
      "userId": 1,
      "users": [
        1
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billable` | boolean |  |
| `billingType` | string |  |
| `code` | string |  |
| `complete` | boolean |  |
| `createdOn` | date |  |
| `description` | string |  |
| `flatBilling` | boolean |  |
| `id` | number |  |
| `name` | string |  |
| `priority` | number |  |
| `projectId` | number |  |
| `statusId` | number |  |
| `tasklistId` | number |  |
| `updatedOn` | date |  |
| `userId` | number |  |
| `users` | array<number> |  |

## Native endpoint

Through the native Paymo API, this operation is `GET tasks` (base URL `https://app.paymoapp.com/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-tasks.md) for the provider-specific parameters and requirements.

