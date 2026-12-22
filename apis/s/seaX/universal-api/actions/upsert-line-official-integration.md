# SeaX: Upsert LINE Official Integration

Updates LINE Official integration settings in SeaX.

```
POST https://connect.mindcloud.co/v2/universal/apps/seaX/actions/upsert-line-official-integration/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SeaX `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seaX/actions/upsert-line-official-integration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seaX/actions/upsert-line-official-integration/run', {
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

Through the native SeaX API, this operation is `PUT /line_official` (base URL `https://seax.seasalt.ai/seax-api/api/v1/workspace/{{credentials.workspaceId}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upsert-line-official-integration.md) for the provider-specific parameters and requirements.

