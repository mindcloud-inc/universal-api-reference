# Agentset: List Ingest Jobs

Retrieves ingest jobs from an Agentset namespace.

```
POST https://connect.mindcloud.co/v2/universal/apps/agentset/actions/list-ingest-jobs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agentset `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agentset/actions/list-ingest-jobs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "namespaceId": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agentset/actions/list-ingest-jobs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
      "pagination": {
        "hasMore": true,
        "nextCursor": "string",
        "prevCursor": "string"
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
| `data` | array<object> |  |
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
| `pagination` | object |  |
| `pagination.hasMore` | boolean |  |
| `pagination.nextCursor` | string |  |
| `pagination.prevCursor` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Agentset API, this operation is `GET /v1/namespace/:namespaceId/ingest-jobs` (base URL `https://api.agentset.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-ingest-jobs.md) for the provider-specific parameters and requirements.

