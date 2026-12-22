# Library of Congress Universal API Examples

These examples use the MindCloud API key and Library of Congress connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Collection

Retrieves a Library of Congress digital collection.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/libraryOfCongress/actions/get-collection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "collectionSlug": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/libraryOfCongress/actions/get-collection/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "collectionSlug": "string"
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

See the full [Get Collection action reference](actions/get-collection.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/libraryOfCongress/latest/actions/get-collection).
