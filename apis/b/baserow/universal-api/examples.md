# Baserow Universal API Examples

These examples use the MindCloud API key and Baserow connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List All Tables

Retrieves all accessible tables from Baserow.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/baserow/actions/list-all-tables/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/baserow/actions/list-all-tables/run', {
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
      "databaseId": 1,
      "id": 1,
      "name": "Ava Chen",
      "order": 1
    }
  ],
  "meta": {}
}
```

See the full [List All Tables action reference](actions/list-all-tables.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/baserow/latest/actions/list-all-tables).

## Batch Create Rows

Creates multiple rows in a Baserow table.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/baserow/actions/batch-create-rows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tableId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/baserow/actions/batch-create-rows/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tableId": 1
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
      "items": [
        {
          "active": true,
          "id": 1,
          "name": "Ava Chen",
          "order": "string",
          "started": "2026-05-07T12:00:00.000Z"
        }
      ]
    }
  ],
  "meta": {}
}
```

See the full [Batch Create Rows action reference](actions/batch-create-rows.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/baserow/latest/actions/batch-create-rows).
