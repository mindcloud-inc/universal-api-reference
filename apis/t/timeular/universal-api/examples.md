# Timeular Universal API Examples

These examples use the MindCloud API key and Timeular connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Generate Report

Generates a time entry report in your Timeular workspace.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeular/actions/generate-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "date": "string",
    "fileType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timeular/actions/generate-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "date": "string",
      "fileType": "string"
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
      "timeEntries": [
        {
          "activity": {
            "color": "string",
            "folderId": "string",
            "id": "string",
            "name": "Ava Chen"
          },
          "duration": {
            "startedAt": "string",
            "stoppedAt": "string"
          },
          "folder": {
            "id": "string",
            "name": "Ava Chen"
          },
          "id": "string",
          "note": {
            "mentions": [
              {
                "folderId": "string",
                "id": 1,
                "key": "string",
                "label": "string",
                "scope": "string"
              }
            ],
            "tags": [
              [
                "string"
              ]
            ],
            "text": "string"
          },
          "timezone": "string",
          "user": {
            "email": "ava@example.com",
            "id": "string",
            "name": "Ava Chen"
          }
        }
      ]
    }
  ],
  "meta": {}
}
```

See the full [Generate Report action reference](actions/generate-report.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/timeular/latest/actions/generate-report).

## Add Member to Folder

Adds a member to a folder in your Timeular workspace.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeular/actions/add-member-to-folder/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com",
    "folderId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timeular/actions/add-member-to-folder/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "ava@example.com",
      "folderId": "string"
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
      "accessLevel": "string",
      "email": "ava@example.com",
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Add Member to Folder action reference](actions/add-member-to-folder.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/timeular/latest/actions/add-member-to-folder).
