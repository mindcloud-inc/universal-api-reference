# Revel Digital: Update Alert



```
POST https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/update-alert/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Revel Digital `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/update-alert/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/revelDigital/actions/update-alert/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Encrypted alert identifier. |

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

Through the native Revel Digital API, this operation is `PUT /alerts/:id` (base URL `https://api.reveldigital.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-alert.md) for the provider-specific parameters and requirements.

