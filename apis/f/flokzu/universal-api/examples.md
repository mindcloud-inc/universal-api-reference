# Flokzu Universal API Examples

These examples use the MindCloud API key and Flokzu connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Echo



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flokzu/actions/echo/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flokzu/actions/echo/run', {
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
      "param_string": "string"
    }
  ],
  "meta": {}
}
```

See the full [Echo action reference](actions/echo.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/flokzu/latest/actions/echo).

## Add Record



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flokzu/actions/add-record/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flokzu/actions/add-record/run', {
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
      "id": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Record action reference](actions/add-record.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/flokzu/latest/actions/add-record).
