# Agentset: Retrieve Ingest Job

Retrieves an ingest job from Agentset by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/agentset/actions/retrieve-ingest-job/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agentset `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agentset/actions/retrieve-ingest-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "jobId": "string",
    "namespaceId": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agentset/actions/retrieve-ingest-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "jobId": "string",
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
| `jobId` | string | yes | The ingest job ID. |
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
        "externalId": "string",
        "failedAt": "string",
        "id": "string",
        "name": "Ava Chen",
        "namespaceId": "Ava Chen",
        "payload": {},
        "preProcessingAt": "string",
        "processingAt": "string",
        "queuedAt": "string",
        "status": "string",
        "tenantId": "string"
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
| `data.externalId` | string |  |
| `data.failedAt` | string |  |
| `data.id` | string |  |
| `data.name` | string |  |
| `data.namespaceId` | string |  |
| `data.payload` | object |  |
| `data.preProcessingAt` | string |  |
| `data.processingAt` | string |  |
| `data.queuedAt` | string |  |
| `data.status` | string |  |
| `data.tenantId` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Agentset API, this operation is `GET /v1/namespace/:namespaceId/ingest-jobs/:jobId` (base URL `https://api.agentset.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-ingest-job.md) for the provider-specific parameters and requirements.

