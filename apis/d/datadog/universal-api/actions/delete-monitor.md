# Datadog: Delete Monitor

Deletes an existing monitor from Datadog.

```
POST https://connect.mindcloud.co/v2/universal/apps/datadog/actions/delete-monitor/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datadog `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datadog/actions/delete-monitor/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "monitorId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datadog/actions/delete-monitor/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "monitorId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `monitorId` | number | yes | The ID of the monitor to delete. |
| `force` | string | no | Delete the monitor even if it is referenced by other resources. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deletedMonitorId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deletedMonitorId` | number | ID of the deleted monitor. |

## Native endpoint

Through the native Datadog API, this operation is `DELETE /api/v1/monitor/:monitor_id` (base URL `https://api.us5.datadoghq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-monitor.md) for the provider-specific parameters and requirements.

