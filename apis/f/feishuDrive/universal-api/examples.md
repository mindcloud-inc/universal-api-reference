# Feishu Drive Universal API Examples

These examples use the MindCloud API key and Feishu Drive connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Check File Task

Retrieves a file task status from Feishu Drive.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/feishuDrive/actions/check-file-task/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/feishuDrive/actions/check-file-task/run', {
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
  "data": [
    {
      "code": 1,
      "data": {
        "status": "string"
      },
      "msg": "string"
    }
  ],
  "meta": {}
}
```

See the full [Check File Task action reference](actions/check-file-task.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/feishuDrive/latest/actions/check-file-task).

## Copy File

Creates a file copy in Feishu Drive.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/feishuDrive/actions/copy-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileToken": "string",
    "folderToken": "string",
    "name": "Ava Chen",
    "type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/feishuDrive/actions/copy-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileToken": "string",
      "folderToken": "string",
      "name": "Ava Chen",
      "type": "string"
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
      "code": 1,
      "data": {
        "file": {
          "name": "Ava Chen",
          "parent_token": "string",
          "token": "string",
          "type": "string",
          "url": "https://example.com"
        }
      },
      "msg": "string"
    }
  ],
  "meta": {}
}
```

See the full [Copy File action reference](actions/copy-file.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/feishuDrive/latest/actions/copy-file).
