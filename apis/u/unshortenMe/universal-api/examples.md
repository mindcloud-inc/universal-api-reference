# Unshorten.Me Universal API Examples

These examples use the MindCloud API key and Unshorten.Me connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Unshorten URL

Retrieves an unshortened destination URL from Unshorten.Me.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unshortenMe/actions/unshorten-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://bit.ly/3DKWm5t"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/unshortenMe/actions/unshorten-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://bit.ly/3DKWm5t"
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
      "shortened_url": "https://example.com",
      "success": true,
      "unshortened_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Unshorten URL action reference](actions/unshorten-url.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/unshortenMe/latest/actions/unshorten-url).
