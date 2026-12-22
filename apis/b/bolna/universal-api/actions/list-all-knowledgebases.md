# Bolna: List All Knowledgebases

Retrieves all knowledgebases in your Bolna account.

```
POST https://connect.mindcloud.co/v2/universal/apps/bolna/actions/list-all-knowledgebases/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bolna `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bolna/actions/list-all-knowledgebases/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bolna/actions/list-all-knowledgebases/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "agentCount": 1,
      "chunkSize": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "fileName": "Ava Chen",
      "isUsedByAgents": true,
      "languageSupport": "string",
      "overlapping": 1,
      "ragId": "string",
      "similarityTopK": 1,
      "source": "string",
      "sourceType": "string",
      "status": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "vectorId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agentCount` | number |  |
| `chunkSize` | number |  |
| `createdAt` | date |  |
| `fileName` | string |  |
| `isUsedByAgents` | boolean |  |
| `languageSupport` | string |  |
| `overlapping` | number |  |
| `ragId` | string |  |
| `similarityTopK` | number |  |
| `source` | string |  |
| `sourceType` | string |  |
| `status` | string |  |
| `updatedAt` | date |  |
| `vectorId` | string |  |

## Native endpoint

Through the native Bolna API, this operation is `GET /knowledgebase/all` (base URL `https://api.bolna.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-all-knowledgebases.md) for the provider-specific parameters and requirements.

