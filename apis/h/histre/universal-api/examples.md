# Histre Universal API Examples

These examples use the MindCloud API key and Histre connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Retrieve User Settings

Retrieves user settings from Histre.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/histre/actions/retrieve-user-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/histre/actions/retrieve-user-settings/run', {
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
      "email": "ava@example.com",
      "external_id": "string",
      "history": true,
      "org_name": "Ava Chen",
      "pagesize": 1,
      "plan": "string",
      "tz": "string",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Retrieve User Settings action reference](actions/retrieve-user-settings.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/histre/latest/actions/retrieve-user-settings).

## Add Notes to Collections

Adds notes to collections in Histre.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/histre/actions/add-notes-to-collections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "urlItemItemIds[]": [
      "https://example.com"
    ],
    "bookIds[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/histre/actions/add-notes-to-collections/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "urlItemItemIds[]": ["https://example.com"],
      "bookIds[]": ["string"]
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

See the full [Add Notes to Collections action reference](actions/add-notes-to-collections.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/histre/latest/actions/add-notes-to-collections).
