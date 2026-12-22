# Moxie: List Project Task Stages

Retrieves project task stages from Moxie.

```
POST https://connect.mindcloud.co/v2/universal/apps/moxie/actions/list-project-task-stages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Moxie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moxie/actions/list-project-task-stages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moxie/actions/list-project-task-stages/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "clientApproval": true,
      "clientApprovalReminderDays": 1,
      "complete": true,
      "hexColor": "string",
      "id": "string",
      "label": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clientApproval` | boolean |  |
| `clientApprovalReminderDays` | number |  |
| `complete` | boolean |  |
| `hexColor` | string |  |
| `id` | string |  |
| `label` | string |  |

## Native endpoint

Through the native Moxie API, this operation is `GET /action/taskStages/list` (base URL `https://pod01.withmoxie.com/api/public`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-project-task-stages.md) for the provider-specific parameters and requirements.

