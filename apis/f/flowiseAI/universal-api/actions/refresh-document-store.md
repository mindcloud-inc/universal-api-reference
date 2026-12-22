# FlowiseAI: Refresh Document Store

Reprocesses all documents in a FlowiseAI document store.

```
POST https://connect.mindcloud.co/v2/universal/apps/flowiseAI/actions/refresh-document-store/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FlowiseAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flowiseAI/actions/refresh-document-store/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flowiseAI/actions/refresh-document-store/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `body` | object | no | JSON body with documented document store refresh fields. |
| `id` | string | yes | Document store ID for refresh. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addedDocs": [
        {}
      ],
      "numAdded": 1,
      "numDeleted": 1,
      "numSkipped": 1,
      "numUpdated": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addedDocs` | array<object> |  |
| `numAdded` | number |  |
| `numDeleted` | number |  |
| `numSkipped` | number |  |
| `numUpdated` | number |  |

## Native endpoint

Through the native FlowiseAI API, this operation is `POST /document-store/refresh/{id}` (base URL `https://cloud.flowiseai.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/refresh-document-store.md) for the provider-specific parameters and requirements.

