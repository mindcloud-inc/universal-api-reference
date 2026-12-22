# Scale Universal API Examples

These examples use the MindCloud API key and Scale connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Multiple Projects



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scale/actions/get-multiple-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scale/actions/get-multiple-projects/run', {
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
      "projects": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Get Multiple Projects action reference](actions/get-multiple-projects.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/scale/latest/actions/get-multiple-projects).

## Cancel Batch



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scale/actions/cancel-batch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scale/actions/cancel-batch/run', {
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
      "id": "string",
      "metadata": {},
      "name": "Ava Chen",
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Cancel Batch action reference](actions/cancel-batch.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/scale/latest/actions/cancel-batch).
