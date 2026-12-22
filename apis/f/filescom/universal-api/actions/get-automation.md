# Files.com: Get Automation

Finds an automation in Files.com by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/filescom/actions/get-automation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Files.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/filescom/actions/get-automation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/filescom/actions/get-automation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Numeric automation ID. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "automation": "string",
      "description": "string",
      "disabled": true,
      "id": 1,
      "interval": "string",
      "name": "Ava Chen",
      "path": "string",
      "source": "string",
      "trigger": "string",
      "workspace_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `automation` | string |  |
| `description` | string |  |
| `disabled` | boolean |  |
| `id` | number |  |
| `interval` | string |  |
| `name` | string |  |
| `path` | string |  |
| `source` | string |  |
| `trigger` | string |  |
| `workspace_id` | number |  |

## Native endpoint

Through the native Files.com API, this operation is `GET /automations/:id` (base URL `{{credentials.siteUrl}}/api/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-automation.md) for the provider-specific parameters and requirements.

