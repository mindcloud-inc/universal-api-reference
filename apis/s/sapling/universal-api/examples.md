# Sapling Universal API Examples

These examples use the MindCloud API key and Sapling connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Dictionary Entries

Retrieves custom dictionary entries from Sapling.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sapling/actions/list-dictionary-entries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sapling/actions/list-dictionary-entries/run', {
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
      "created_at": "string",
      "entry": "string",
      "id": "string",
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Dictionary Entries action reference](actions/list-dictionary-entries.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/sapling/latest/actions/list-dictionary-entries).

## Accept Completion

Records an accepted autocomplete completion in Sapling.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sapling/actions/accept-completion/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "completionId": "string",
    "query": "string",
    "completion": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sapling/actions/accept-completion/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "completionId": "string",
      "query": "string",
      "completion": "string"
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
      "result": "string"
    }
  ],
  "meta": {}
}
```

See the full [Accept Completion action reference](actions/accept-completion.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/sapling/latest/actions/accept-completion).
