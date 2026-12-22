# Globalping Universal API Examples

These examples use the MindCloud API key and Globalping connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Limits

Retrieves current Globalping usage limits.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/globalping/actions/get-limits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/globalping/actions/get-limits/run', {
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
      "credits": {},
      "rateLimit": {}
    }
  ],
  "meta": {}
}
```

See the full [Get Limits action reference](actions/get-limits.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/globalping/latest/actions/get-limits).

## Create DNS A Measurement

Creates a DNS A measurement in Globalping.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/globalping/actions/create-dns-a-measurement/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "target": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/globalping/actions/create-dns-a-measurement/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "target": "string"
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
      "id": "string",
      "probesCount": 1
    }
  ],
  "meta": {}
}
```

See the full [Create DNS A Measurement action reference](actions/create-dns-a-measurement.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/globalping/latest/actions/create-dns-a-measurement).
