# Rowform: List Webhooks

Retrieves webhook subscriptions from Rowform.

```
POST https://connect.mindcloud.co/v2/universal/apps/rowform/actions/list-webhooks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rowform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rowform/actions/list-webhooks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rowform/actions/list-webhooks/run', {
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
      "created_at": "2026-05-07T12:00:00.000Z",
      "event_type": "string",
      "form_id": "string",
      "id": "string",
      "is_active": true,
      "target_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date |  |
| `event_type` | string |  |
| `form_id` | string |  |
| `id` | string |  |
| `is_active` | boolean |  |
| `target_url` | string |  |

## Native endpoint

Through the native Rowform API, this operation is `GET /api/zapier/hooks` (base URL `https://app.rowform.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-webhooks.md) for the provider-specific parameters and requirements.

