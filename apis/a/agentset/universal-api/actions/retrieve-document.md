# Agentset: Retrieve Document

Retrieves a document from Agentset by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/agentset/actions/retrieve-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agentset `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agentset/actions/retrieve-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "documentId": "string",
    "namespaceId": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agentset/actions/retrieve-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "documentId": "string",
      "namespaceId": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `documentId` | string | yes | The document ID. |
| `namespaceId` | string | yes | The Agentset namespace ID, prefixed with ns_. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "completedAt": "string",
        "config": {},
        "createdAt": "string",
        "error": "string",
        "failedAt": "string",
        "id": "string",
        "ingestJobId": "string",
        "name": "Ava Chen",
        "preProcessingAt": "string",
        "processingAt": "string",
        "properties": {},
        "queuedAt": "string",
        "source": {},
        "status": "string",
        "tenantId": "string",
        "totalCharacters": 1,
        "totalChunks": 1,
        "totalPages": 1,
        "totalTokens": 1
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |
| `data.completedAt` | string |  |
| `data.config` | object |  |
| `data.createdAt` | string |  |
| `data.error` | string |  |
| `data.failedAt` | string |  |
| `data.id` | string |  |
| `data.ingestJobId` | string |  |
| `data.name` | string |  |
| `data.preProcessingAt` | string |  |
| `data.processingAt` | string |  |
| `data.properties` | object |  |
| `data.queuedAt` | string |  |
| `data.source` | object |  |
| `data.status` | string |  |
| `data.tenantId` | string |  |
| `data.totalCharacters` | number |  |
| `data.totalChunks` | number |  |
| `data.totalPages` | number |  |
| `data.totalTokens` | number |  |
| `success` | boolean |  |

## Native endpoint

Through the native Agentset API, this operation is `GET /v1/namespace/:namespaceId/documents/:documentId` (base URL `https://api.agentset.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-document.md) for the provider-specific parameters and requirements.

