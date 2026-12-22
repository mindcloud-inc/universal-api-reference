# Faraday Universal API Examples

These examples use the MindCloud API key and Faraday connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current Account Usage

Retrieves current account usage metrics from Faraday.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/faraday/actions/get-current-account-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/faraday/actions/get-current-account-usage/run', {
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
      "finishedAt": "string",
      "id": "string",
      "startedAt": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Current Account Usage action reference](actions/get-current-account-usage.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/faraday/latest/actions/get-current-account-usage).

## Archive Stream

Archives an existing stream in Faraday.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/faraday/actions/archive-stream/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/faraday/actions/archive-stream/run', {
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
      "value": "string"
    }
  ],
  "meta": {}
}
```

See the full [Archive Stream action reference](actions/archive-stream.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/faraday/latest/actions/archive-stream).
