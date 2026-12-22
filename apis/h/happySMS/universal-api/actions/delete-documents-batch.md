# Happy SMS: Delete Documents Batch



```
POST https://connect.mindcloud.co/v2/universal/apps/happySMS/actions/delete-documents-batch/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Happy SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/happySMS/actions/delete-documents-batch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "queryFilter": "label=='\''mindcloud-nonexistent'\''"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/happySMS/actions/delete-documents-batch/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "queryFilter": "label=='mindcloud-nonexistent'"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `queryFilter` | string | yes | RSQL filter expression selecting documents to delete. Default: `label=='mindcloud-nonexistent'`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deleted": true,
      "queryFilter": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deleted` | boolean | Whether the matching documents were deleted. |
| `queryFilter` | string | Filter used to select deleted documents. |

## Native endpoint

Through the native Happy SMS API, this operation is `DELETE /api/v1/protected/domain/custom-data/bulk/documents` (base URL `https://www.api.nc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-documents-batch.md) for the provider-specific parameters and requirements.

