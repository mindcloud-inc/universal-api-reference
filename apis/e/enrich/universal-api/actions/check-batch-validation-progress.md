# Enrich.so: Check Batch Validation Progress

Retrieves batch email validation progress from Enrich.so.

```
POST https://connect.mindcloud.co/v2/universal/apps/enrich/actions/check-batch-validation-progress/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Enrich.so `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/enrich/actions/check-batch-validation-progress/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "batchId": "665a1f4e2c3b7800129dce01"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/enrich/actions/check-batch-validation-progress/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "batchId": "665a1f4e2c3b7800129dce01"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `batchId` | string | yes | Batch ID returned by the batch validation submit action. Default: `665a1f4e2c3b7800129dce01`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "batchId": "string",
      "processedItems": 1,
      "progress": 1,
      "status": "string",
      "totalItems": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `batchId` | string | Batch identifier. |
| `processedItems` | number | Items processed so far. |
| `progress` | number | Completion percentage from 0 to 100. |
| `status` | string | Current batch status. |
| `totalItems` | number | Total items in the batch. |

## Native endpoint

Through the native Enrich.so API, this operation is `GET /email-validation/batch/{batchId}` (base URL `https://dev.enrich.so/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-batch-validation-progress.md) for the provider-specific parameters and requirements.

