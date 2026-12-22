# OpenRouter Universal API Examples

These examples use the MindCloud API key and OpenRouter connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current API Key

Retrieves the current API key from OpenRouter.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openRouter/actions/get-current-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openRouter/actions/get-current-api-key/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [Get Current API Key action reference](actions/get-current-api-key.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/openRouter/latest/actions/get-current-api-key).

## Assign Keys To Guardrail

Assigns API keys to a guardrail in OpenRouter.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openRouter/actions/assign-keys-to-guardrail/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "keyHashes[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openRouter/actions/assign-keys-to-guardrail/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "keyHashes[]": ["string"]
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

See the full [Assign Keys To Guardrail action reference](actions/assign-keys-to-guardrail.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/openRouter/latest/actions/assign-keys-to-guardrail).
