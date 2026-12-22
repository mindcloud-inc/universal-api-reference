# data.world Universal API Examples

These examples use the MindCloud API key and data.world connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Describe a SQL Query

Describes a SQL query in data.world.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataworld/actions/describe-sql-query/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataworld/actions/describe-sql-query/run', {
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
      "fields": [
        {
          "name": "Ava Chen",
          "type": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

See the full [Describe a SQL Query action reference](actions/describe-sql-query.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dataworld/latest/actions/describe-sql-query).

## Add Files from URLs

Adds files from URLs to a dataset in data.world.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataworld/actions/add-files-from-urls/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataworld/actions/add-files-from-urls/run', {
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
      "file": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Files from URLs action reference](actions/add-files-from-urls.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dataworld/latest/actions/add-files-from-urls).
