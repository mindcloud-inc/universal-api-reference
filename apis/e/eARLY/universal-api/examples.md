# EARLY Universal API Examples

These examples use the MindCloud API key and EARLY connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Generate Report

Generates a report in EARLY.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eARLY/actions/generate-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "date.start": "string",
    "date.end": "string",
    "fileType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eARLY/actions/generate-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "date.start": "string",
      "date.end": "string",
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
  "data": [],
  "meta": {}
}
```

See the full [Generate Report action reference](actions/generate-report.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/eARLY/latest/actions/generate-report).

## Add Member to Folder

Adds a member to an EARLY folder.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eARLY/actions/add-member-to-folder/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "folderId": "340665",
    "email": "apps@mindcloud.co",
    "accessLevel": "full"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eARLY/actions/add-member-to-folder/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "folderId": "340665",
      "email": "apps@mindcloud.co",
      "accessLevel": "full"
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

See the full [Add Member to Folder action reference](actions/add-member-to-folder.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/eARLY/latest/actions/add-member-to-folder).
