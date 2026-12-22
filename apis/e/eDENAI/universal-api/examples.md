# EDEN AI Universal API Examples

These examples use the MindCloud API key and EDEN AI connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Credits

Retrieves your available credits from EDEN AI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eDENAI/actions/get-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eDENAI/actions/get-credits/run', {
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
      "credits": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Credits action reference](actions/get-credits.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/eDENAI/latest/actions/get-credits).

## Moderate Text

Creates a text moderation request in EDEN AI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eDENAI/actions/moderate-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eDENAI/actions/moderate-text/run', {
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
      "cost": "string",
      "error": {},
      "feature": "string",
      "originalResponse": {},
      "output": {
        "items": [
          {}
        ],
        "nsfwLikelihood": 1,
        "nsfwLikelihoodScore": 1
      },
      "provider": "string",
      "status": "string",
      "subfeature": "string"
    }
  ],
  "meta": {}
}
```

See the full [Moderate Text action reference](actions/moderate-text.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/eDENAI/latest/actions/moderate-text).
