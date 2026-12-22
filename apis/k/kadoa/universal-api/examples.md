# Kadoa Universal API Examples

These examples use the MindCloud API key and Kadoa connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Schemas



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kadoa/actions/list-schemas/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kadoa/actions/list-schemas/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "data": [
        {}
      ],
      "error": true
    }
  ],
  "meta": {}
}
```

See the full [List Schemas action reference](actions/list-schemas.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/kadoa/latest/actions/list-schemas).

## Bulk Approve Rules



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kadoa/actions/bulk-approve-rules/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ruleIds": "string",
    "workflowId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kadoa/actions/bulk-approve-rules/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ruleIds": "string",
      "workflowId": "string"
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

See the full [Bulk Approve Rules action reference](actions/bulk-approve-rules.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/kadoa/latest/actions/bulk-approve-rules).
