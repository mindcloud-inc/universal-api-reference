# HoneyHive: Get Session

Retrieves an existing session from HoneyHive.

```
POST https://connect.mindcloud.co/v2/universal/apps/honeyHive/actions/get-session/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HoneyHive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/honeyHive/actions/get-session/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sessionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/honeyHive/actions/get-session/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sessionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sessionId` | string | yes | Session ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "childrenIds": [
        "string"
      ],
      "config": {},
      "duration": 1,
      "endTime": 1,
      "error": "string",
      "eventId": "string",
      "eventName": "Ava Chen",
      "eventType": "string",
      "feedback": {},
      "inputs": {},
      "metadata": {},
      "metrics": {},
      "outputs": {},
      "parentId": "string",
      "projectId": "string",
      "sessionId": "string",
      "source": "string",
      "startTime": 1,
      "userProperties": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `childrenIds` | array<string> |  |
| `config` | object |  |
| `duration` | number |  |
| `endTime` | number |  |
| `error` | string |  |
| `eventId` | string |  |
| `eventName` | string |  |
| `eventType` | string |  |
| `feedback` | object |  |
| `inputs` | object |  |
| `metadata` | object |  |
| `metrics` | object |  |
| `outputs` | object |  |
| `parentId` | string |  |
| `projectId` | string |  |
| `sessionId` | string |  |
| `source` | string |  |
| `startTime` | number |  |
| `userProperties` | object |  |

## Native endpoint

Through the native HoneyHive API, this operation is `GET /session/{session_id}` (base URL `https://api.honeyhive.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-session.md) for the provider-specific parameters and requirements.

