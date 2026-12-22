# mittwald: List Project Backup Schedules

Retrieves project backup schedules from mittwald API.

```
POST https://connect.mindcloud.co/v2/universal/apps/mittwaldAPI/actions/list-project-backup-schedules/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a mittwald `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mittwaldAPI/actions/list-project-backup-schedules/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mittwaldAPI/actions/list-project-backup-schedules/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | Project ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cronExpression": "string",
      "enabled": true,
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cronExpression` | string |  |
| `enabled` | boolean |  |
| `id` | string |  |

## Native endpoint

Through the native mittwald API, this operation is `GET /v2/projects/:projectId/backup-schedules` (base URL `https://api.mittwald.de`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-project-backup-schedules.md) for the provider-specific parameters and requirements.

