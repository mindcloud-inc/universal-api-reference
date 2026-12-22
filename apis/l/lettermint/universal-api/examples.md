# Lettermint Universal API Examples

These examples use the MindCloud API key and Lettermint connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Ping API

Retrieves Lettermint API status and authentication check results.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lettermint/actions/ping-api/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lettermint/actions/ping-api/run', {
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
      "value": "string"
    }
  ],
  "meta": {}
}
```

See the full [Ping API action reference](actions/ping-api.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/lettermint/latest/actions/ping-api).

## Send Email

Sends a single email through Lettermint.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lettermint/actions/send-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "string",
    "subject": "string",
    "to[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lettermint/actions/send-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "string",
      "subject": "string",
      "to[]": ["string"]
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
      "message_id": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Send Email action reference](actions/send-email.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/lettermint/latest/actions/send-email).
