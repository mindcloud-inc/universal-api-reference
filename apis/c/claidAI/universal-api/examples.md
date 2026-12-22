# Claid AI Universal API Examples

These examples use the MindCloud API key and Claid AI connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Storage Types

Retrieves supported storage types from Claid AI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/claidAI/actions/list-storage-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/claidAI/actions/list-storage-types/run', {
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

See the full [List Storage Types action reference](actions/list-storage-types.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/claidAI/latest/actions/list-storage-types).

## Create Scene

Creates a scene in Claid AI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/claidAI/actions/create-scene/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "object": {},
    "scene": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/claidAI/actions/create-scene/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "object": {},
      "scene": {}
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
      "input": {},
      "output": [
        {}
      ],
      "profiling": {}
    }
  ],
  "meta": {}
}
```

See the full [Create Scene action reference](actions/create-scene.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/claidAI/latest/actions/create-scene).
