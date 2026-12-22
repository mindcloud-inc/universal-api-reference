# Postman: Create Monitor

Creates a new monitor in Postman.

```
POST https://connect.mindcloud.co/v2/universal/apps/postman/actions/create-monitor/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Postman `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postman/actions/create-monitor/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "monitor.name": "Ava Chen",
    "monitor.collection": "string",
    "monitor.schedule.cron": "string",
    "monitor.schedule.timezone": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postman/actions/create-monitor/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "monitor.name": "Ava Chen",
      "monitor.collection": "string",
      "monitor.schedule.cron": "string",
      "monitor.schedule.timezone": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspace` | string | no |  |
| `monitor.name` | string | yes |  |
| `monitor.collection` | string | yes |  |
| `monitor.environment` | string | no |  |
| `monitor.schedule.cron` | string | yes |  |
| `monitor.schedule.timezone` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "monitor": {
        "active": true,
        "id": "string",
        "name": "Ava Chen",
        "uid": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `monitor.active` | boolean |  |
| `monitor.id` | string |  |
| `monitor.name` | string |  |
| `monitor.uid` | string |  |

## Native endpoint

Through the native Postman API, this operation is `POST /monitors` (base URL `https://api.getpostman.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-monitor.md) for the provider-specific parameters and requirements.

