# DeskTime Universal API Examples

These examples use the MindCloud API key and DeskTime connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Company Account

Retrieves your company account details from DeskTime.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deskTime/actions/get-company-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deskTime/actions/get-company-account/run', {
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
      "__request_time": "string",
      "name": "Ava Chen",
      "timezone_identifier": "string",
      "work_duration": "string",
      "work_ends": "string",
      "work_start_tracking": "string",
      "work_starts": "string",
      "work_stop_tracking": "string",
      "working_days": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Company Account action reference](actions/get-company-account.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/deskTime/latest/actions/get-company-account).

## Create Project

Creates a new project in DeskTime with an optional task.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deskTime/actions/create-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project": "MindCloud Sandbox"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deskTime/actions/create-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project": "MindCloud Sandbox"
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
      "__request_time": "string",
      "project": {}
    }
  ],
  "meta": {}
}
```

See the full [Create Project action reference](actions/create-project.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/deskTime/latest/actions/create-project).
