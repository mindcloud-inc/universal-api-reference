# PrintNode: List Printer Print Jobs by Set

Retrieves specific print jobs for specific printers from PrintNode.

```
POST https://connect.mindcloud.co/v2/universal/apps/printNode/actions/list-printer-print-jobs-by-set/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PrintNode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/printNode/actions/list-printer-print-jobs-by-set/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/printNode/actions/list-printer-print-jobs-by-set/run', {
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
      "contentType": "string",
      "createTimestamp": "2026-05-07T12:00:00.000Z",
      "expireAt": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "printer": {
        "description": "string",
        "id": 1,
        "name": "Ava Chen",
        "state": "string"
      },
      "source": "string",
      "state": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contentType` | string | Type of content submitted to PrintNode. |
| `createTimestamp` | date | Timestamp when the print job was created. |
| `expireAt` | date | Expiration timestamp for the print job when present. |
| `id` | number | Print job identifier. |
| `printer.description` | string | Printer description for the print job. |
| `printer.id` | number | Printer identifier for the print job. |
| `printer.name` | string | Printer name for the print job. |
| `printer.state` | string | Printer state for the print job. |
| `source` | string | Source description for the print job. |
| `state` | string | Current print job state. |
| `title` | string | Print job title. |

## Native endpoint

Through the native PrintNode API, this operation is `GET /printers/:printerSet/printjobs/:printJobSet` (base URL `https://api.printnode.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-printer-print-jobs-by-set.md) for the provider-specific parameters and requirements.

