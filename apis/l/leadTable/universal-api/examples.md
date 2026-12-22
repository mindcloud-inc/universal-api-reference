# LeadTable Universal API Examples

These examples use the MindCloud API key and LeadTable connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Check authentication



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadTable/actions/check-authentication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadTable/actions/check-authentication/run', {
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
      "auth": true
    }
  ],
  "meta": {}
}
```

See the full [Check authentication action reference](actions/check-authentication.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/leadTable/latest/actions/check-authentication).

## Attach webhook



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadTable/actions/attach-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com",
    "topic": "Change status",
    "layer": "Agency"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadTable/actions/attach-webhook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com",
      "topic": "Change status",
      "layer": "Agency"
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
      "externalHookId": "string",
      "message": "string"
    }
  ],
  "meta": {}
}
```

See the full [Attach webhook action reference](actions/attach-webhook.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/leadTable/latest/actions/attach-webhook).
