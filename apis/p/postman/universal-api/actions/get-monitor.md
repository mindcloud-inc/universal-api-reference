# Postman: Get Monitor

Retrieves details for a monitor from Postman.

```
POST https://connect.mindcloud.co/v2/universal/apps/postman/actions/get-monitor/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Postman `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postman/actions/get-monitor/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "monitorId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postman/actions/get-monitor/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "monitorId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `monitorId` | string | yes | The monitor's ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "monitor": {
        "active": true,
        "collectionUid": "string",
        "environmentUid": "string",
        "id": "string",
        "name": "Ava Chen",
        "options": {
          "followRedirects": true,
          "strictSSL": true
        },
        "schedule": {
          "cron": "string",
          "nextRun": "2026-05-07T12:00:00.000Z",
          "timezone": "string"
        },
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
| `monitor.collectionUid` | string |  |
| `monitor.environmentUid` | string |  |
| `monitor.id` | string |  |
| `monitor.name` | string |  |
| `monitor.options.followRedirects` | boolean |  |
| `monitor.options.strictSSL` | boolean |  |
| `monitor.schedule.cron` | string |  |
| `monitor.schedule.nextRun` | date |  |
| `monitor.schedule.timezone` | string |  |
| `monitor.uid` | string |  |

## Native endpoint

Through the native Postman API, this operation is `GET /monitors/:monitorId` (base URL `https://api.getpostman.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-monitor.md) for the provider-specific parameters and requirements.

