# Veracity Learning: List Statements

Retrieves statements from Veracity Learning.

```
POST https://connect.mindcloud.co/v2/universal/apps/veracityLearning/actions/list-statements/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Veracity Learning `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/veracityLearning/actions/list-statements/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/veracityLearning/actions/list-statements/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `agent` | object | no | Filter statements to a specific xAPI Agent JSON object. |
| `verb` | string | no | Filter statements by verb IRI. |
| `activity` | string | no | Filter statements by activity IRI. |
| `registration` | string | no | Filter statements by registration UUID. |
| `since` | date | no | Return statements stored after this timestamp. |
| `until` | date | no | Return statements stored before this timestamp. |
| `format` | string | no | Select the xAPI statement response format. |
| `attachments` | boolean | no | Include attachment content when supported. |
| `ascending` | boolean | no | Return statements in ascending stored order. |
| `relatedActivities` | boolean | no | Include statements related to the supplied activity hierarchy. |
| `relatedAgents` | boolean | no | Include statements related to the supplied agent hierarchy. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actor": {},
      "authority": {},
      "context": {},
      "id": "string",
      "object": {},
      "result": {},
      "stored": "2026-05-07T12:00:00.000Z",
      "timestamp": "2026-05-07T12:00:00.000Z",
      "verb": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actor` | object | Statement actor details |
| `authority` | object | Authority that asserted the statement |
| `context` | object | Statement context metadata |
| `id` | string | Unique xAPI statement identifier |
| `object` | object | Learning activity or target object |
| `result` | object | Statement result payload when present |
| `stored` | date | Timestamp when the LRS stored the statement |
| `timestamp` | date | Original statement timestamp |
| `verb` | object | xAPI verb metadata |

## Native endpoint

Through the native Veracity Learning API, this operation is `GET /statements` (base URL `https://sample-lrs-rafehwe.lrs.io/xapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-statements.md) for the provider-specific parameters and requirements.

