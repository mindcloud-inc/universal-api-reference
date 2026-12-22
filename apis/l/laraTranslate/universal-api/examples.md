# Lara Translate Universal API Examples

These examples use the MindCloud API key and Lara Translate connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List supported languages

Retrieves supported languages from Lara Translate.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/laraTranslate/actions/list-supported-languages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/laraTranslate/actions/list-supported-languages/run', {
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

See the full [List supported languages action reference](actions/list-supported-languages.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/laraTranslate/latest/actions/list-supported-languages).

## Add translation unit to memory

Adds a translation unit to a Lara Translate memory.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/laraTranslate/actions/add-translation-unit-to-memory/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "mem_123",
    "source": "en-US",
    "target": "it-IT",
    "sentence": "string",
    "translation": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/laraTranslate/actions/add-translation-unit-to-memory/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "mem_123",
      "source": "en-US",
      "target": "it-IT",
      "sentence": "string",
      "translation": "string"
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
      "begin": 1,
      "channel": 1,
      "end": 1,
      "id": "string",
      "progress": 1,
      "size": 1
    }
  ],
  "meta": {}
}
```

See the full [Add translation unit to memory action reference](actions/add-translation-unit-to-memory.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/laraTranslate/latest/actions/add-translation-unit-to-memory).
