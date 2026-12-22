# PhantomBuster Universal API Examples

These examples use the MindCloud API key and PhantomBuster connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Branches

Retrieves branches from PhantomBuster.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/list-branches/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/list-branches/run', {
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
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [List Branches action reference](actions/list-branches.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/phantomBuster/latest/actions/list-branches).

## Launch Agent

Launches an agent in PhantomBuster.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/launch-agent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/phantomBuster/actions/launch-agent/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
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

See the full [Launch Agent action reference](actions/launch-agent.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/phantomBuster/latest/actions/launch-agent).
