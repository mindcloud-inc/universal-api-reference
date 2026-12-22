# SeekTable Universal API Examples

These examples use the MindCloud API key and SeekTable connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Reports

Retrieves saved reports from your SeekTable account.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seekTable/actions/list-reports/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seekTable/actions/list-reports/run', {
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
      "canEdit": true,
      "canShareToTeam": true,
      "config": "string",
      "createDate": "string",
      "cubeId": "string",
      "id": "string",
      "isPublic": true,
      "isSubscribed": true,
      "name": "Ava Chen",
      "reportType": "string",
      "shared": true,
      "updateDate": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [List Reports action reference](actions/list-reports.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/seekTable/latest/actions/list-reports).

## Add Team Members

Adds team members to a SeekTable account.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seekTable/actions/add-team-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "1",
    "emails[]": [
      "ava@example.com"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seekTable/actions/add-team-members/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "1",
      "emails[]": ["ava@example.com"]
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

See the full [Add Team Members action reference](actions/add-team-members.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/seekTable/latest/actions/add-team-members).
