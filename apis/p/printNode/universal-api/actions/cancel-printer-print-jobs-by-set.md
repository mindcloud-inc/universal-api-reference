# PrintNode: Cancel Printer Print Jobs by Set

Cancels specific undelivered print jobs for specific printers in PrintNode.

```
POST https://connect.mindcloud.co/v2/universal/apps/printNode/actions/cancel-printer-print-jobs-by-set/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PrintNode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/printNode/actions/cancel-printer-print-jobs-by-set/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "printerSet": "string",
    "printJobSet": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/printNode/actions/cancel-printer-print-jobs-by-set/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "printerSet": "string",
      "printJobSet": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `printerSet` | string | yes | Comma-separated PrintNode printer IDs. |
| `printJobSet` | string | yes | Comma-separated PrintNode print job IDs. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "value": [
        1
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | array<number> | IDs of the print jobs cancelled by the delete request. |

## Native endpoint

Through the native PrintNode API, this operation is `DELETE /printers/:printerSet/printjobs/:printJobSet` (base URL `https://api.printnode.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cancel-printer-print-jobs-by-set.md) for the provider-specific parameters and requirements.

