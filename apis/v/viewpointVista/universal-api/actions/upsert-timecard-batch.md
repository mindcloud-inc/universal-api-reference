# Viewpoint Vista: Upsert Timecard Batch

Upsert TimeCard Batch

```
POST https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/upsert-timecard-batch/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Viewpoint Vista `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/upsert-timecard-batch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "co": 1,
    "mth": "2026-05-01",
    "prGroup": 1,
    "prEndDate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/viewpointVista/actions/upsert-timecard-batch/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "co": 1,
      "mth": "2026-05-01",
      "prGroup": 1,
      "prEndDate": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `co` | number | yes | Vista PR company. |
| `mth` | string | yes | Posting month for the batch. Format: YYYY-MM-DD. Example: `2026-05-01`. |
| `prGroup` | number | yes | Vista payroll group for the batch. |
| `prEndDate` | string | yes | Payroll period end date. Format: YYYY-MM-DD. |
| `notes` | string | no | Optional notes for the timecard batch. |
| `batchCustomId` | string | no | Optional custom ID for identifying the same timecard batch across Upsert calls. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lockBatch` | boolean | no | Keep the batch locked after processing the action. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "operation": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `operation` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Viewpoint Vista API, this operation is `POST v1/direct/subscribers/{{credentials.subscriberCode}}/vista/pr/2/data/time_batches/actions/upsert` (base URL `https://api.xchange.trimble.com/connect/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upsert-timecard-batch.md) for the provider-specific parameters and requirements.

