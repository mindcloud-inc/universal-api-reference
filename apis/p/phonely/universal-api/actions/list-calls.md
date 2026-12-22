# Phonely: List Calls

Retrieves calls for a Phonely agent.

```
POST https://connect.mindcloud.co/v2/universal/apps/phonely/actions/list-calls/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Phonely `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/phonely/actions/list-calls/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "agentId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/phonely/actions/list-calls/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "agentId": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `agentId` | string | yes | The ID of the agent whose calls you want to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "abTestId": {},
      "abTestSuccess": true,
      "abTestType": {},
      "agentId": "string",
      "businessPhoneNumber": {},
      "campaignId": {},
      "cOutcome": "string",
      "cSentiment": "string",
      "cTopic": {},
      "customerPhoneNumber": {},
      "draftAgentId": {},
      "draftAgentVersion": {},
      "duration": 1,
      "endedAt": "string",
      "endedReason": "string",
      "id": "string",
      "mode": "string",
      "read": true,
      "recordingUrl": "https://example.com",
      "startedAt": "string",
      "status": "string",
      "type": "string",
      "workflowPathHistory": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `abTestId` | object |  |
| `abTestSuccess` | boolean |  |
| `abTestType` | object |  |
| `agentId` | string |  |
| `businessPhoneNumber` | object |  |
| `campaignId` | object |  |
| `cOutcome` | string |  |
| `cSentiment` | string |  |
| `cTopic` | object |  |
| `customerPhoneNumber` | object |  |
| `draftAgentId` | object |  |
| `draftAgentVersion` | object |  |
| `duration` | number |  |
| `endedAt` | string |  |
| `endedReason` | string |  |
| `id` | string |  |
| `mode` | string |  |
| `read` | boolean |  |
| `recordingUrl` | string |  |
| `startedAt` | string |  |
| `status` | string |  |
| `type` | string |  |
| `workflowPathHistory` | object |  |

## Native endpoint

Through the native Phonely API, this operation is `GET /api/calls/{{agentId}}` (base URL `https://app.phonely.ai`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-calls.md) for the provider-specific parameters and requirements.

