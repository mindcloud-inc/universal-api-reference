# Handelsregister AI Universal API Examples

These examples use the MindCloud API key and Handelsregister AI connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search Organizations

Finds organizations in Handelsregister AI by search query.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/handelsregisterAI/actions/search-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "BMW AG"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/handelsregisterAI/actions/search-organizations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "BMW AG"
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
      "meta": {},
      "results": [
        {}
      ],
      "total": 1
    }
  ],
  "meta": {}
}
```

See the full [Search Organizations action reference](actions/search-organizations.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/handelsregisterAI/latest/actions/search-organizations).

## Create API Token

Creates a new API token in Handelsregister AI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/handelsregisterAI/actions/create-api-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tokenName": "codex-temp-token"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/handelsregisterAI/actions/create-api-token/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tokenName": "codex-temp-token"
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
      "abilities": [
        "string"
      ],
      "created_at": "string",
      "expires_at": "string",
      "meta": {},
      "name": "Ava Chen",
      "token": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create API Token action reference](actions/create-api-token.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/handelsregisterAI/latest/actions/create-api-token).
