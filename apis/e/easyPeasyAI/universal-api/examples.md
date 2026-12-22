# Easy-Peasy.AI Universal API Examples

These examples use the MindCloud API key and Easy-Peasy.AI connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Presets

Retrieves text generation presets from Easy-Peasy.AI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyPeasyAI/actions/list-presets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyPeasyAI/actions/list-presets/run', {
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

See the full [List Presets action reference](actions/list-presets.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/easyPeasyAI/latest/actions/list-presets).

## Chat Completions

Creates a chat completion in Easy-Peasy.AI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyPeasyAI/actions/chat-completions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "messages[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyPeasyAI/actions/chat-completions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "messages[]": [{}]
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

See the full [Chat Completions action reference](actions/chat-completions.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/easyPeasyAI/latest/actions/chat-completions).
