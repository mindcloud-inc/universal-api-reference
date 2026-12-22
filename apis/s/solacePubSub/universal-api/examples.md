# Solace PubSub+ Universal API Examples

These examples use the MindCloud API key and Solace PubSub+ connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get API Tokens

Retrieves API tokens from Solace PubSub+.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/solacePubSub/actions/get-api-tokens/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/solacePubSub/actions/get-api-tokens/run', {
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
      "id": "string",
      "name": "Ava Chen",
      "organizationId": "string",
      "permissions": [
        "string"
      ],
      "resourceAssignments": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Get API Tokens action reference](actions/get-api-tokens.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/solacePubSub/latest/actions/get-api-tokens).
