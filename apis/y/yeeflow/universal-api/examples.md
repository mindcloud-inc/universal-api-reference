# Yeeflow Universal API Examples

These examples use the MindCloud API key and Yeeflow connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Departments



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yeeflow/actions/list-departments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yeeflow/actions/list-departments/run', {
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
      "Data": [
        "string"
      ],
      "Message": "string",
      "Status": 1,
      "TotalCount": 1
    }
  ],
  "meta": {}
}
```

See the full [List Departments action reference](actions/list-departments.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/yeeflow/latest/actions/list-departments).

## Add Users To Group



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yeeflow/actions/add-users-to-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yeeflow/actions/add-users-to-group/run', {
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
      "Data": "string",
      "Message": "string",
      "Status": 1,
      "TotalCount": 1
    }
  ],
  "meta": {}
}
```

See the full [Add Users To Group action reference](actions/add-users-to-group.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/yeeflow/latest/actions/add-users-to-group).
