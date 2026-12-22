# Storyblok Universal API Examples

These examples use the MindCloud API key and Storyblok connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current Space

Retrieves the current space from Storyblok.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/storyblok/actions/get-current-space/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/storyblok/actions/get-current-space/run', {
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
      "space": {
        "domain": "string",
        "id": 1,
        "languageCodes": [
          "string"
        ],
        "name": "Ava Chen",
        "version": 1
      }
    }
  ],
  "meta": {}
}
```

See the full [Get Current Space action reference](actions/get-current-space.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/storyblok/latest/actions/get-current-space).
