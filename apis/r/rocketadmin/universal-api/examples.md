# Rocketadmin Universal API Examples

These examples use the MindCloud API key and Rocketadmin connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Check API Key



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rocketadmin/actions/check-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rocketadmin/actions/check-api-key/run', {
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
      "message": "string",
      "result": true
    }
  ],
  "meta": {}
}
```

See the full [Check API Key action reference](actions/check-api-key.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/rocketadmin/latest/actions/check-api-key).

## Add Table Row



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rocketadmin/actions/add-table-row/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "connectionId": "string",
    "tableName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rocketadmin/actions/add-table-row/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "connectionId": "string",
      "tableName": "Ava Chen"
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
      "completed": true,
      "course_id": {
        "id": "string",
        "title": "string"
      },
      "enrolled_at": "string",
      "id": "string",
      "progress": "string",
      "user_id": {
        "full_name": "Ava Chen",
        "id": "string"
      }
    }
  ],
  "meta": {}
}
```

See the full [Add Table Row action reference](actions/add-table-row.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/rocketadmin/latest/actions/add-table-row).
