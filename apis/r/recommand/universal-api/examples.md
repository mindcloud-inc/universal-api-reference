# Recommand Universal API Examples

These examples use the MindCloud API key and Recommand connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Verify Authentication

Validates the current Recommand API credentials.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recommand/actions/verify-authentication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recommand/actions/verify-authentication/run', {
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
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Verify Authentication action reference](actions/verify-authentication.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/recommand/latest/actions/verify-authentication).

## Assign Label to Document

Assigns a label to a Recommand document.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recommand/actions/assign-label-to-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "documentid": "string",
    "labelid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recommand/actions/assign-label-to-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "documentid": "string",
      "labelid": "string"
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
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Assign Label to Document action reference](actions/assign-label-to-document.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/recommand/latest/actions/assign-label-to-document).
