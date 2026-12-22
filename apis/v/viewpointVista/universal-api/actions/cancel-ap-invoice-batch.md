# Viewpoint Vista: Cancel AP Invoice Batch



```
POST https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/cancel-ap-invoice-batch/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Viewpoint Vista `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/cancel-ap-invoice-batch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "co": 1,
    "mth": "YYYY-MM-01",
    "batchId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/cancel-ap-invoice-batch/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "co": 1,
      "mth": "YYYY-MM-01",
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
| `co` | number | yes | Enter the Vista company number from 1 to 255. |
| `mth` | string | yes | Use the first day of the batch accounting month in YYYY-MM-01 format. Example: `YYYY-MM-01`. |
| `batchId` | number | yes | ID of the invoice batch to cancel. Cancellation fails if another user has locked the batch. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `clearBatch` | boolean | no | When enabled, Vista attempts to remove the entries before canceling the batch. Leave off to cancel only an empty batch. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Viewpoint Vista API returns.

## Native endpoint

Through the native Viewpoint Vista API, this operation is `POST v1/direct/subscribers/:subscriber_code/vista/ap/2/data/inv_batches/actions/cancel` (base URL `https://api.xchange.trimble.com/connect/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cancel-ap-invoice-batch.md) for the provider-specific parameters and requirements.

