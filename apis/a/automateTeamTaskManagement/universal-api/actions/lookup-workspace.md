# Automate Team - Task Management: Lookup Workspace



```
POST https://connect.mindcloud.co/v2/universal/apps/automateTeamTaskManagement/actions/lookup-workspace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Automate Team - Task Management `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/automateTeamTaskManagement/actions/lookup-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "apiKeyFilter": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/automateTeamTaskManagement/actions/lookup-workspace/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "apiKeyFilter": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `apiKeyFilter` | string | yes | PostgREST filter for the tenant API key, for example eq.<api-key>. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "name": "Ava Chen",
      "status": true,
      "workspace_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `name` | string |  |
| `status` | boolean |  |
| `workspace_id` | number |  |

## Native endpoint

Through the native Automate Team - Task Management API, this operation is `GET /rest/v1/api_key` (base URL `https://api.automatebusiness.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-workspace.md) for the provider-specific parameters and requirements.

