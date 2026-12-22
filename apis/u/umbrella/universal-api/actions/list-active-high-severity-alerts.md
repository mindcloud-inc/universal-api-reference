# Umbrella: List Active High Severity Alerts

Retrieves active high-severity alerts from Umbrella.

```
POST https://connect.mindcloud.co/v2/universal/apps/umbrella/actions/list-active-high-severity-alerts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Umbrella `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/umbrella/actions/list-active-high-severity-alerts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/umbrella/actions/list-active-high-severity-alerts/run', {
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
      "alertId": "string",
      "context": {},
      "created_at": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "modified_at": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "organization_id": 1,
      "rule_id": 1,
      "rule_type_id": 1,
      "severity": 1,
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alertId` | string |  |
| `context` | object |  |
| `created_at` | date |  |
| `description` | string |  |
| `modified_at` | date |  |
| `name` | string |  |
| `organization_id` | number |  |
| `rule_id` | number |  |
| `rule_type_id` | number |  |
| `severity` | number |  |
| `status` | number |  |

## Native endpoint

Through the native Umbrella API, this operation is `GET https://api.sse.cisco.com/admin/v2/alerting/alerts?filters={"status":1,"severity":1}` (base URL `https://api.umbrella.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-active-high-severity-alerts.md) for the provider-specific parameters and requirements.

