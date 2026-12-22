# Tisane Labs Universal API Examples

These examples use the MindCloud API key and Tisane Labs connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Languages

Retrieves supported languages from Tisane Labs.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tisaneLabs/actions/list-languages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tisaneLabs/actions/list-languages/run', {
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
      "encoding": "string",
      "englishName": "Ava Chen",
      "fontFace": "string",
      "isLatinScript": true,
      "isoCode": "string",
      "loaded": true,
      "name": "Ava Chen",
      "rightToLeft": true,
      "segmentation": "string",
      "systemLanguage": true
    }
  ],
  "meta": {}
}
```

See the full [List Languages action reference](actions/list-languages.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/tisaneLabs/latest/actions/list-languages).
