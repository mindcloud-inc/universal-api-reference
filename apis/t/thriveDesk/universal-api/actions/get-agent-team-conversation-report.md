# ThriveDesk: Get Agent Team Conversation Report



```
POST https://connect.mindcloud.co/v2/universal/apps/thriveDesk/actions/get-agent-team-conversation-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ThriveDesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/thriveDesk/actions/get-agent-team-conversation-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "inboxId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/thriveDesk/actions/get-agent-team-conversation-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "inboxId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `inboxId` | string | yes | The inbox ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "end_date": "2026-05-07T12:00:00.000Z",
      "metrics": {},
      "start_date": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Report response payload. |
| `end_date` | date | Report end date when returned. |
| `metrics` | object | Report metrics grouped by the provider. |
| `start_date` | date | Report start date when returned. |

## Native endpoint

Through the native ThriveDesk API, this operation is `GET /v1/reports/{{inboxId}}/agent-team-conversations` (base URL `https://api.thrivedesk.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-agent-team-conversation-report.md) for the provider-specific parameters and requirements.

