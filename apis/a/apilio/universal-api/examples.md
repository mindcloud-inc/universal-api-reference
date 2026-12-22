# Apilio Universal API Examples

These examples use the MindCloud API key and Apilio connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Boolean Variables



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/apilio/actions/list-boolean-variables/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/apilio/actions/list-boolean-variables/run', {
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
      "name": "Ava Chen",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "uuid": "string",
      "value": true
    }
  ],
  "meta": {}
}
```

See the full [List Boolean Variables action reference](actions/list-boolean-variables.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/apilio/latest/actions/list-boolean-variables).

## Evaluate Logicblock



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/apilio/actions/evaluate-logicblock/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uuid": "a40f21df-7707-4898-9688-69bf1f8dd184"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/apilio/actions/evaluate-logicblock/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uuid": "a40f21df-7707-4898-9688-69bf1f8dd184"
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
      "active": true,
      "evaluate": true,
      "name": "Ava Chen",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

See the full [Evaluate Logicblock action reference](actions/evaluate-logicblock.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/apilio/latest/actions/evaluate-logicblock).
