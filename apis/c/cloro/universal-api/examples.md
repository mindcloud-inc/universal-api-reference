# Cloro Universal API Examples

These examples use the MindCloud API key and Cloro connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Countries



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloro/actions/list-countries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloro/actions/list-countries/run', {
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
      "countryCode": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Countries action reference](actions/list-countries.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/cloro/latest/actions/list-countries).

## Create Async Task



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloro/actions/create-async-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskType": "string",
    "payload": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloro/actions/create-async-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskType": "string",
      "payload": {}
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
      "credits": {
        "creditsCharged": 1,
        "creditsToCharge": 1
      },
      "success": true,
      "task": {
        "createdAt": "2026-05-07T12:00:00.000Z",
        "id": "string",
        "idempotencyKey": "string",
        "priority": 1,
        "status": "string",
        "taskType": "string"
      }
    }
  ],
  "meta": {}
}
```

See the full [Create Async Task action reference](actions/create-async-task.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/cloro/latest/actions/create-async-task).
