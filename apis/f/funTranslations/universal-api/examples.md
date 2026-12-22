# Fun Translations Universal API Examples

These examples use the MindCloud API key and Fun Translations connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Translate to Dothraki



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/funTranslations/actions/translate-dothraki/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/funTranslations/actions/translate-dothraki/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "string"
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
      "contents": {},
      "success": {}
    }
  ],
  "meta": {}
}
```

See the full [Translate to Dothraki action reference](actions/translate-dothraki.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/funTranslations/latest/actions/translate-dothraki).
