# Roborabbit Universal API Examples

These examples use the MindCloud API key and Roborabbit connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Account

Retrieves account status and quota usage from Roborabbit.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/roborabbit/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/roborabbit/actions/get-account/run', {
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
      "apiQuota": 1,
      "apiUsage": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "plan": "string",
      "uid": "string",
      "workspace": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Account action reference](actions/get-account.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/roborabbit/latest/actions/get-account).

## Create Run

Creates a new run for a Roborabbit task.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/roborabbit/actions/create-run/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskUid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/roborabbit/actions/create-run/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskUid": "string"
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "finishedInSeconds": 1,
      "metadata": "string",
      "outputs": [
        "string"
      ],
      "status": "string",
      "steps": [
        {}
      ],
      "task": "string",
      "uid": "string",
      "videoUrl": "https://example.com",
      "webhookUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Create Run action reference](actions/create-run.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/roborabbit/latest/actions/create-run).
