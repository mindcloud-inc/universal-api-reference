# WorkAdventure Universal API Examples

These examples use the MindCloud API key and WorkAdventure connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Ping map storage

Checks whether WorkAdventure map storage is reachable.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/workAdventure/actions/ping-map-storage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/workAdventure/actions/ping-map-storage/run', {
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
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Ping map storage action reference](actions/ping-map-storage.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/workAdventure/latest/actions/ping-map-storage).

## Copy map file

Copies a file in WorkAdventure map storage.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/workAdventure/actions/copy-map-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "source": "string",
    "destination": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/workAdventure/actions/copy-map-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "source": "string",
      "destination": "string"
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
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Copy map file action reference](actions/copy-map-file.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/workAdventure/latest/actions/copy-map-file).
