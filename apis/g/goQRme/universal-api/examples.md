# goQR.me Universal API Examples

These examples use the MindCloud API key and goQR.me connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Read QR Code

Reads a QR code with goQR.me.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goQRme/actions/read-qr-code/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goQRme/actions/read-qr-code/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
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
      "symbol": [
        {
          "data": "string",
          "error": "string",
          "seq": 1
        }
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Read QR Code action reference](actions/read-qr-code.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/goQRme/latest/actions/read-qr-code).

## Create QR Code

Creates a QR code with goQR.me.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goQRme/actions/create-qr-code/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "data": "Hello World"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goQRme/actions/create-qr-code/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "data": "Hello World"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Create QR Code action reference](actions/create-qr-code.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/goQRme/latest/actions/create-qr-code).
