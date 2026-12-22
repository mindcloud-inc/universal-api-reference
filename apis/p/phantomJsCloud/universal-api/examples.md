# PhantomJsCloud Universal API Examples

These examples use the MindCloud API key and PhantomJsCloud connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Render Page as Text

Renders a page as plain text in PhantomJsCloud.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/phantomJsCloud/actions/render-page-as-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/phantomJsCloud/actions/render-page-as-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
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
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Render Page as Text action reference](actions/render-page-as-text.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/phantomJsCloud/latest/actions/render-page-as-text).
