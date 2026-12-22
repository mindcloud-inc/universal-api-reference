# Encodian - Barcode Universal API Examples

These examples use the MindCloud API key and Encodian - Barcode connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Barcode - Read Document Status



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/encodianBarcode/actions/barcode-read-document-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "operationId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/encodianBarcode/actions/barcode-read-document-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "operationId": "string"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "barcodes": [
        "string"
      ],
      "Errors": [
        "string"
      ],
      "HttpStatusCode": 1,
      "HttpStatusMessage": "string",
      "OperationId": "string",
      "OperationStatus": "string"
    }
  ],
  "meta": {}
}
```

See the full [Barcode - Read Document Status action reference](actions/barcode-read-document-status.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/encodianBarcode/latest/actions/barcode-read-document-status).

## Barcode - Create



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/encodianBarcode/actions/barcode-create/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "barcodeType": "0",
    "barcodeData": "string",
    "barcodeImageFormat": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/encodianBarcode/actions/barcode-create/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "barcodeType": "0",
      "barcodeData": "string",
      "barcodeImageFormat": "0"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "Errors": [
        "string"
      ],
      "FileContent": "string",
      "Filename": "Ava Chen",
      "HttpStatusCode": 1,
      "HttpStatusMessage": "string",
      "OperationId": "string",
      "OperationStatus": "string"
    }
  ],
  "meta": {}
}
```

See the full [Barcode - Create action reference](actions/barcode-create.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/encodianBarcode/latest/actions/barcode-create).
