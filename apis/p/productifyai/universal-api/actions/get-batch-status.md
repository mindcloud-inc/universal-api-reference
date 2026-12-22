# Productify.ai: Get Batch Status



```
POST https://connect.mindcloud.co/v2/universal/apps/productifyai/actions/get-batch-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Productify.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/productifyai/actions/get-batch-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "batchId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/productifyai/actions/get-batch-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "batchId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `batchId` | number | yes | Batch identifier returned by a Productify.ai batch creation endpoint. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "batchId": 1,
      "createdDate": "2026-05-07T12:00:00.000Z",
      "hasError": true,
      "itemCount": 1,
      "itemProcessedCount": 1,
      "lastUpdatedDate": "2026-05-07T12:00:00.000Z",
      "responseMessage": "string",
      "status": "string",
      "statusMessage": "string",
      "wasSuccessful": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `batchId` | number |  |
| `createdDate` | date |  |
| `hasError` | boolean |  |
| `itemCount` | number |  |
| `itemProcessedCount` | number |  |
| `lastUpdatedDate` | date |  |
| `responseMessage` | string |  |
| `status` | string |  |
| `statusMessage` | string |  |
| `wasSuccessful` | boolean |  |

## Native endpoint

Through the native Productify.ai API, this operation is `GET /Batch/Status` (base URL `https://api.productify.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-batch-status.md) for the provider-specific parameters and requirements.

