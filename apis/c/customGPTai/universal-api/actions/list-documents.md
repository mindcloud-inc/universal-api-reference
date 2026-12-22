# CustomGPT.ai: List Documents

Retrieves documents from a CustomGPT.ai agent.

```
POST https://connect.mindcloud.co/v2/universal/apps/customGPTai/actions/list-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CustomGPT.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/customGPTai/actions/list-documents/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/customGPTai/actions/list-documents/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | yes | The project ID whose documents should be listed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "crawlStatus": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "indexStatus": "string",
      "isFile": true,
      "isRefreshable": true,
      "pageUrl": "https://example.com",
      "pageUrlHash": "https://example.com",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `crawlStatus` | string |  |
| `createdAt` | date |  |
| `id` | number |  |
| `indexStatus` | string |  |
| `isFile` | boolean |  |
| `isRefreshable` | boolean |  |
| `pageUrl` | string |  |
| `pageUrlHash` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native CustomGPT.ai API, this operation is `GET /projects/:projectId/pages` (base URL `https://app.customgpt.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-documents.md) for the provider-specific parameters and requirements.

