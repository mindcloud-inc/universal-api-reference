# Zoho Sheet Universal API Examples

These examples use the MindCloud API key and Zoho Sheet connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List All Workbooks

Retrieves all workbooks from Zoho Sheet.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoSheet/actions/list-all-workbooks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoSheet/actions/list-all-workbooks/run', {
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
      "method": "string",
      "resourceCount": 1,
      "resourceEndIndex": 1,
      "resourceStartIndex": 1,
      "status": "string",
      "workbooks": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

See the full [List All Workbooks action reference](actions/list-all-workbooks.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/zohoSheet/latest/actions/list-all-workbooks).

## Add Records to Table

Adds records to a table in Zoho Sheet.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoSheet/actions/add-records-to-table/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "resourceId": "string",
    "tableName": "Ava Chen",
    "jsonData": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoSheet/actions/add-records-to-table/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "resourceId": "string",
      "tableName": "Ava Chen",
      "jsonData": "string"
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
      "method": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Records to Table action reference](actions/add-records-to-table.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/zohoSheet/latest/actions/add-records-to-table).
