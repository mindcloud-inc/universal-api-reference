# AppWright Universal API Examples

These examples use the MindCloud API key and AppWright connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search SQL

Retrieves AppWright data with a SQL select query.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appWright/actions/search-sql/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "SQL": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appWright/actions/search-sql/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "SQL": "string"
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

See the full [Search SQL action reference](actions/search-sql.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/appWright/latest/actions/search-sql).

## Create Job

Creates a new job in AppWright.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appWright/actions/create-job/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cmd": "awCreateJob"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appWright/actions/create-job/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cmd": "awCreateJob"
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

See the full [Create Job action reference](actions/create-job.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/appWright/latest/actions/create-job).
