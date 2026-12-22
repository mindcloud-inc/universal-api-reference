# DomoAI Universal API Examples

These examples use the MindCloud API key and DomoAI connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Task

Retrieves task status and outputs from DomoAI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/domoAI/actions/get-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/domoAI/actions/get-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskId": "string"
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

See the full [Get Task action reference](actions/get-task.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/domoAI/latest/actions/get-task).

## Create Image to Video Task

Creates a new image-to-video task in DomoAI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/domoAI/actions/create-image-to-video-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "model": "animate-2.4-faster",
    "image.domoaiUri": "string",
    "seconds": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/domoAI/actions/create-image-to-video-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "model": "animate-2.4-faster",
      "image.domoaiUri": "string",
      "seconds": 1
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

See the full [Create Image to Video Task action reference](actions/create-image-to-video-task.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/domoAI/latest/actions/create-image-to-video-task).
