# Moodo & Moodo AIR Universal API Examples

These examples use the MindCloud API key and Moodo & Moodo AIR connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Boxes

Retrieves Moodo boxes available to the current user.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moodoMoodoAIR/actions/list-boxes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moodoMoodoAIR/actions/list-boxes/run', {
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
      "boxes": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Boxes action reference](actions/list-boxes.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/moodoMoodoAIR/latest/actions/list-boxes).

## Accept Terms And Conditions

Accepts the Terms and Conditions in Moodo.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moodoMoodoAIR/actions/accept-terms-and-conditions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moodoMoodoAIR/actions/accept-terms-and-conditions/run', {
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
      "accepted": true
    }
  ],
  "meta": {}
}
```

See the full [Accept Terms And Conditions action reference](actions/accept-terms-and-conditions.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/moodoMoodoAIR/latest/actions/accept-terms-and-conditions).
