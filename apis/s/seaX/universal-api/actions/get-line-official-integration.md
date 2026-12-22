# SeaX: Get LINE Official Integration

Retrieves LINE Official integration settings from SeaX by phone.

```
POST https://connect.mindcloud.co/v2/universal/apps/seaX/actions/get-line-official-integration/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SeaX `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seaX/actions/get-line-official-integration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "phoneId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seaX/actions/get-line-official-integration/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "phoneId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `phoneId` | string | yes | Phone identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bot_basic_id": "string",
      "channel_id": "string",
      "created_time": "string",
      "rich_menu_id": "string",
      "service_provider_account_id": "string",
      "status": "string",
      "updated_time": "string",
      "webhook_enabled": true,
      "webhook_endpoint": "string",
      "workspace_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bot_basic_id` | string |  |
| `channel_id` | string |  |
| `created_time` | string |  |
| `rich_menu_id` | string |  |
| `service_provider_account_id` | string |  |
| `status` | string |  |
| `updated_time` | string |  |
| `webhook_enabled` | boolean |  |
| `webhook_endpoint` | string |  |
| `workspace_id` | string |  |

## Native endpoint

Through the native SeaX API, this operation is `GET /line_official/phone/{phone_id}` (base URL `https://seax.seasalt.ai/seax-api/api/v1/workspace/{{credentials.workspaceId}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-line-official-integration.md) for the provider-specific parameters and requirements.

