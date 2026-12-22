# Timekit: Get Current App

Retrieves the current app from Timekit.

```
POST https://connect.mindcloud.co/v2/universal/apps/timekit/actions/get-current-app/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timekit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timekit/actions/get-current-app/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timekit/actions/get-current-app/run', {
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
      "api_trial_expires_at": "2026-05-07T12:00:00.000Z",
      "created_at": "2026-05-07T12:00:00.000Z",
      "creator_resource_id": "string",
      "id": "string",
      "role": "string",
      "settings": {},
      "slug": "string",
      "test_mode": true,
      "updated_at": "2026-05-07T12:00:00.000Z",
      "webhook_secret": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `api_trial_expires_at` | date |  |
| `created_at` | date |  |
| `creator_resource_id` | string |  |
| `id` | string |  |
| `role` | string |  |
| `settings` | object |  |
| `slug` | string |  |
| `test_mode` | boolean |  |
| `updated_at` | date |  |
| `webhook_secret` | string |  |

## Native endpoint

Through the native Timekit API, this operation is `GET /app` (base URL `https://api.timekit.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-app.md) for the provider-specific parameters and requirements.

