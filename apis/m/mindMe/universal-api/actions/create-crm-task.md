# MindMe: Create CRM Task

Creates a new CRM task in MindMe.

```
POST https://connect.mindcloud.co/v2/universal/apps/mindMe/actions/create-crm-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MindMe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mindMe/actions/create-crm-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mindMe/actions/create-crm-task/run', {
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
| `assignedTo.id` | string | no |  |
| `assignedTo.isTeam` | string | no |  |
| `detail` | string | no |  |
| `due.am` | string | no |  |
| `due.date` | string | no |  |
| `due.hour` | string | no |  |
| `due.minute` | string | no |  |
| `parentAccountId` | string | no |  |
| `priority` | string | no |  |
| `subAccountId` | string | no |  |
| `title` | string | no |  |
| `userId` | string | no |  |
| `withContactId` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native MindMe API returns.

## Native endpoint

Through the native MindMe API, this operation is `POST /api/CRM/CreateTask` (base URL `https://prodapi.mindmemobile.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-crm-task.md) for the provider-specific parameters and requirements.

