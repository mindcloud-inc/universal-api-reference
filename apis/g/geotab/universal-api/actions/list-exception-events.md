# Geotab: List Exception Events

Lists exception events by device, rule, and date range. Use the fleet’s idling rule to retrieve recorded idle intervals and durations.

```
POST https://connect.mindcloud.co/v2/universal/apps/geotab/actions/list-exception-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Geotab `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/geotab/actions/list-exception-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "deviceId": "b123",
    "ruleId": "string",
    "fromDate": "2026-11-01T00:00:00Z",
    "toDate": "2026-12-01T00:00:00Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/geotab/actions/list-exception-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "deviceId": "b123",
      "ruleId": "string",
      "fromDate": "2026-11-01T00:00:00Z",
      "toDate": "2026-12-01T00:00:00Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `deviceId` | string | yes | Example: `b123`. |
| `ruleId` | string | yes |  |
| `fromDate` | date | yes | Example: `2026-11-01T00:00:00Z`. |
| `toDate` | date | yes | Example: `2026-12-01T00:00:00Z`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `resultsLimit` | number | no | Example: `100`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activeFrom": "string",
      "activeTo": "string",
      "createdDateTime": "string",
      "device": {
        "id": "string"
      },
      "diagnostic": "string",
      "distance": 1,
      "driver": "string",
      "duration": "string",
      "id": "string",
      "lastModifiedDateTime": "string",
      "rule": {
        "id": "string",
        "reason": "string",
        "state": "string"
      },
      "state": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activeFrom` | string |  |
| `activeTo` | string |  |
| `createdDateTime` | string |  |
| `device.id` | string |  |
| `diagnostic` | string |  |
| `distance` | number |  |
| `driver` | string |  |
| `duration` | string |  |
| `id` | string |  |
| `lastModifiedDateTime` | string |  |
| `rule.id` | string |  |
| `rule.reason` | string |  |
| `rule.state` | string |  |
| `state` | string |  |
| `version` | string |  |

## Native endpoint

Through the native Geotab API, this operation is `POST /` (base URL `https://{{credentials.server}}/apiv1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-exception-events.md) for the provider-specific parameters and requirements.

