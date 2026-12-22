# Meetstream AI: Setup Cron

Updates calendar auto-scheduling in Meetstream AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/meetstreamAI/actions/setup-cron/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Meetstream AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/meetstreamAI/actions/setup-cron/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/meetstreamAI/actions/setup-cron/run', {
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
      "auto_schedule_enabled": true,
      "default_bot_config": {},
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `auto_schedule_enabled` | boolean |  |
| `default_bot_config` | object |  |
| `message` | string |  |

## Native endpoint

Through the native Meetstream AI API, this operation is `POST /calendar/auto-schedule/enable` (base URL `https://api.meetstream.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/setup-cron.md) for the provider-specific parameters and requirements.

