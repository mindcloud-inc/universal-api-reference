# Revel Digital: Get Audit Event



```
POST https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/get-audit-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Revel Digital `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/get-audit-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/get-audit-event/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eventId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `eventId` | string | yes | Unique identifier of the audit event. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "account_id": "string",
      "action_name": "Ava Chen",
      "app_id": "string",
      "controller_name": "Ava Chen",
      "duration": "string",
      "event_id": 1,
      "event_type": "string",
      "geo_location": "string",
      "http_method": "string",
      "ip_address": "string",
      "remote_ip_address": "string",
      "response_code": "string",
      "timestamp": "string",
      "user_agent": "string",
      "user_id": "string",
      "user_name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account_id` | string |  |
| `action_name` | string |  |
| `app_id` | string |  |
| `controller_name` | string |  |
| `duration` | string |  |
| `event_id` | number |  |
| `event_type` | string |  |
| `geo_location` | string |  |
| `http_method` | string |  |
| `ip_address` | string |  |
| `remote_ip_address` | string |  |
| `response_code` | string |  |
| `timestamp` | string |  |
| `user_agent` | string |  |
| `user_id` | string |  |
| `user_name` | string |  |

## Native endpoint

Through the native Revel Digital API, this operation is `GET /account/auditevents/:eventId` (base URL `https://api.reveldigital.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-audit-event.md) for the provider-specific parameters and requirements.

