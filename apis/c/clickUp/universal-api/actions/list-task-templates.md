# ClickUp: List Task Templates

Retrieves task templates from a ClickUp Workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/clickUp/actions/list-task-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClickUp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clickUp/actions/list-task-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "teamId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clickUp/actions/list-task-templates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "teamId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `teamId` | list | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "templates": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `templates` | array |  |
| `templates[]` | string |  |

## Native endpoint

Through the native ClickUp API, this operation is `GET team/:team_id/taskTemplate` (base URL `https://api.clickup.com/api/v2/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-task-templates.md) for the provider-specific parameters and requirements.

