# Wiro Universal API Examples

These examples use the MindCloud API key and Wiro connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Explore Models

Retrieves curated AI model collections from Wiro.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wiro/actions/explore-models/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wiro/actions/explore-models/run', {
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
      "errors": [
        "string"
      ],
      "explore": [
        {}
      ],
      "result": true
    }
  ],
  "meta": {}
}
```

See the full [Explore Models action reference](actions/explore-models.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/wiro/latest/actions/explore-models).

## Cancel Task

Cancels a queued task in Wiro.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wiro/actions/cancel-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wiro/actions/cancel-task/run', {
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
      "errors": [
        "string"
      ],
      "result": true
    }
  ],
  "meta": {}
}
```

See the full [Cancel Task action reference](actions/cancel-task.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/wiro/latest/actions/cancel-task).
