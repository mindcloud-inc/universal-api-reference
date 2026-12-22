# Papersign Universal API Examples

These examples use the MindCloud API key and Papersign connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Papersign Spaces



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/papersign/actions/list-papersign-spaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/papersign/actions/list-papersign-spaces/run', {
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
      "has_more": true,
      "limit": 1,
      "results": {
        "spaces": [
          {
            "allow_team_access": true,
            "id": 1,
            "name": "Ava Chen",
            "root_folder_id": 1
          }
        ]
      },
      "skip": 1,
      "status": "string",
      "total": 1
    }
  ],
  "meta": {}
}
```

See the full [List Papersign Spaces action reference](actions/list-papersign-spaces.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/papersign/latest/actions/list-papersign-spaces).

## Cancel Papersign Document



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/papersign/actions/cancel-papersign-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/papersign/actions/cancel-papersign-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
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
      "results": {
        "document": {
          "completed_at_utc": "2026-05-07T12:00:00.000Z",
          "created_at_utc": "2026-05-07T12:00:00.000Z",
          "folder": {
            "id": 1,
            "name": "Ava Chen",
            "space_id": 1
          },
          "id": "string",
          "name": "Ava Chen",
          "sent_at_utc": "2026-05-07T12:00:00.000Z",
          "space": {
            "id": 1,
            "name": "Ava Chen"
          },
          "status": "string",
          "updated_at_utc": "2026-05-07T12:00:00.000Z"
        }
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Cancel Papersign Document action reference](actions/cancel-papersign-document.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/papersign/latest/actions/cancel-papersign-document).
