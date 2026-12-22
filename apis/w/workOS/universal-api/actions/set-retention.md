# WorkOS: Set Retention

Sets retention in your WorkOS environment.

```
POST https://connect.mindcloud.co/v2/universal/apps/workOS/actions/set-retention/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WorkOS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/workOS/actions/set-retention/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "retention_period_in_days": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/workOS/actions/set-retention/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "retention_period_in_days": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Unique identifier of the Organization. |
| `retention_period_in_days` | number | yes | The number of days Audit Log events will be retained. Valid values are `30` and `365`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "message": "string",
      "object": "string",
      "retention_period_in_days": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | WorkOS response field id. |
| `message` | string | WorkOS response field message. |
| `object` | string | WorkOS response field object. |
| `retention_period_in_days` | number | The number of days Audit Log events will be retained before being permanently deleted. Valid values are 30 and 365. |

## Native endpoint

Through the native WorkOS API, this operation is `PUT /organizations/{id}/audit_logs_retention` (base URL `https://api.workos.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/set-retention.md) for the provider-specific parameters and requirements.

