# Nightfall.ai Universal API Examples

These examples use the MindCloud API key and Nightfall.ai connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Violations

Retrieves violations from Nightfall.ai.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nightfallai/actions/list-violations/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nightfallai/actions/list-violations/run', {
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
      "violations": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Violations action reference](actions/list-violations.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/nightfallai/latest/actions/list-violations).

## Annotate Finding

Updates a finding annotation in Nightfall.ai.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nightfallai/actions/annotate-finding/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "findingId": "string",
    "type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nightfallai/actions/annotate-finding/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "findingId": "string",
      "type": "string"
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

See the full [Annotate Finding action reference](actions/annotate-finding.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/nightfallai/latest/actions/annotate-finding).
