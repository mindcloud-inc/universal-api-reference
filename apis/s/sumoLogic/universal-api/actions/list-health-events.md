# Sumo Logic: List Health Events

Retrieves unresolved health events from your Sumo Logic account.

```
POST https://connect.mindcloud.co/v2/universal/apps/sumoLogic/actions/list-health-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sumo Logic `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sumoLogic/actions/list-health-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sumoLogic/actions/list-health-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "details": {
        "description": "string",
        "error": "string",
        "trackerId": "string"
      },
      "eventId": "string",
      "eventName": "Ava Chen",
      "eventTime": "2026-05-07T12:00:00.000Z",
      "resourceIdentity": {
        "id": "string",
        "name": "Ava Chen",
        "type": "string"
      },
      "severityLevel": "string",
      "subsystem": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `details.description` | string |  |
| `details.error` | string |  |
| `details.trackerId` | string |  |
| `eventId` | string |  |
| `eventName` | string |  |
| `eventTime` | date |  |
| `resourceIdentity.id` | string |  |
| `resourceIdentity.name` | string |  |
| `resourceIdentity.type` | string |  |
| `severityLevel` | string |  |
| `subsystem` | string |  |

## Native endpoint

Through the native Sumo Logic API, this operation is `GET /v1/healthEvents` (base URL `https://api.sumologic.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-health-events.md) for the provider-specific parameters and requirements.

