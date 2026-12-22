# Revel Digital: List Alerts



```
POST https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/list-alerts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Revel Digital `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/list-alerts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/list-alerts/run', {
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
      "alert_rule": {},
      "created_on": "string",
      "devices": [
        {}
      ],
      "id": "string",
      "is_active": true,
      "resolved_on": "string",
      "snoozed_until": "string",
      "updated_on": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alert_rule` | object |  |
| `created_on` | string |  |
| `devices` | array<object> |  |
| `id` | string |  |
| `is_active` | boolean |  |
| `resolved_on` | string |  |
| `snoozed_until` | string |  |
| `updated_on` | string |  |

## Native endpoint

Through the native Revel Digital API, this operation is `GET /alerts` (base URL `https://api.reveldigital.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-alerts.md) for the provider-specific parameters and requirements.

