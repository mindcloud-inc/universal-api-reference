# EyeLevel.ai: Lookup Documents

Retrieves documents in EyeLevel.ai by process, bucket, or group.

```
POST https://connect.mindcloud.co/v2/universal/apps/eyeLevelai/actions/lookup-documents/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EyeLevel.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eyeLevelai/actions/lookup-documents/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eyeLevelai/actions/lookup-documents/run', {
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
| `id` | string | yes | A processId, bucketId, or groupId whose associated documents should be listed. |
| `n` | number | no | The maximum number of returned documents. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "documents": [
        {}
      ],
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number | Number of documents returned in this page. |
| `documents` | array<object> | Documents matching the lookup. |
| `total` | number | Total matched documents. |

## Native endpoint

Through the native EyeLevel.ai API, this operation is `GET /ingest/documents/:id` (base URL `https://api.groundx.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-documents.md) for the provider-specific parameters and requirements.

