# Evervault Universal API Examples

These examples use the MindCloud API key and Evervault connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Relays

Retrieves all configured relays from Evervault.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evervault/actions/list-relays/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/evervault/actions/list-relays/run', {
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
      "data": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Relays action reference](actions/list-relays.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/evervault/latest/actions/list-relays).

## Create Client Token

Creates a client token in Evervault.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evervault/actions/create-client-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/evervault/actions/create-client-token/run', {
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
      "createdAt": 1,
      "expiry": 1,
      "id": "string",
      "token": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Client Token action reference](actions/create-client-token.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/evervault/latest/actions/create-client-token).
