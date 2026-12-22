# Better Stack Uptime: Acknowledge Incident

Acknowledges an ongoing incident in Better Stack Uptime.

```
POST https://connect.mindcloud.co/v2/universal/apps/betterStackUptime/actions/acknowledge-incident/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Better Stack Uptime `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/betterStackUptime/actions/acknowledge-incident/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "incidentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/betterStackUptime/actions/acknowledge-incident/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "incidentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `incidentId` | string | yes | Incident ID to acknowledge. |
| `acknowledgedBy` | string | no | Name of the responder acknowledging the incident. |
| `teamName` | string | no | Better Stack team name when required by the token scope. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Better Stack Uptime API returns.

## Native endpoint

Through the native Better Stack Uptime API, this operation is `POST /v3/incidents/:incidentId/acknowledge` (base URL `https://uptime.betterstack.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/acknowledge-incident.md) for the provider-specific parameters and requirements.

