# Gamalogic: Get Batch Status



```
POST https://connect.mindcloud.co/v2/universal/apps/gamalogic/actions/get-batch-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gamalogic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gamalogic/actions/get-batch-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "batchId": "100001"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gamalogic/actions/get-batch-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "batchId": "100001"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `batchId` | number | yes | Unique batch ID returned by the batch verification request. Example: `100001`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": true,
      "processed": 1,
      "status": "string",
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error` | boolean | Whether the request returned an error. |
| `processed` | number | Number of email addresses processed. |
| `status` | string | Batch status such as processing or completed. |
| `total` | number | Total email addresses in the batch. |

## Native endpoint

Through the native Gamalogic API, this operation is `GET /batchstatus` (base URL `https://gamalogic.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-batch-status.md) for the provider-specific parameters and requirements.

