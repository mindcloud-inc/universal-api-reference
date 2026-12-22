# ThingsBoard: Acknowledge Alarm

Acknowledges an alarm in ThingsBoard.

```
POST https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/acknowledge-alarm/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ThingsBoard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/acknowledge-alarm/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "alarmId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/acknowledge-alarm/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "alarmId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `alarmId` | string | yes | The ThingsBoard alarm ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "acknowledged": true,
      "ackTs": 1,
      "cleared": true,
      "createdTime": 1,
      "id": {
        "entityType": "string",
        "id": "string"
      },
      "originator": {
        "id": "string"
      },
      "severity": "string",
      "status": "string",
      "tenantId": {
        "id": "string"
      },
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `acknowledged` | boolean |  |
| `ackTs` | number |  |
| `cleared` | boolean |  |
| `createdTime` | number |  |
| `id.entityType` | string |  |
| `id.id` | string |  |
| `originator.id` | string |  |
| `severity` | string |  |
| `status` | string |  |
| `tenantId.id` | string |  |
| `type` | string |  |

## Native endpoint

Through the native ThingsBoard API, this operation is `POST /alarm/:alarmId/ack` (base URL `{{credentials.baseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/acknowledge-alarm.md) for the provider-specific parameters and requirements.

