# MyHR Universal API Examples

These examples use the MindCloud API key and MyHR connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Employment Statuses



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/myHR/actions/list-employment-statuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/myHR/actions/list-employment-statuses/run', {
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
      "label": "string",
      "object": "string",
      "tag": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Employment Statuses action reference](actions/list-employment-statuses.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/myHR/latest/actions/list-employment-statuses).

## Activate Employee



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/myHR/actions/activate-employee/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dateEffective": "string",
    "employeePid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/myHR/actions/activate-employee/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dateEffective": "string",
      "employeePid": "string"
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
      "comment": "string",
      "dateCreation": "string",
      "dateEffective": "string",
      "dateLastAction": "string",
      "object": "string",
      "pid": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Activate Employee action reference](actions/activate-employee.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/myHR/latest/actions/activate-employee).
