# Storyscale Universal API Examples

These examples use the MindCloud API key and Storyscale connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search Experiences, Sequences, and Assets



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/storyscale/actions/search-experiences-sequences-and-assets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/storyscale/actions/search-experiences-sequences-and-assets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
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
      "data": {},
      "status": {}
    }
  ],
  "meta": {}
}
```

See the full [Search Experiences, Sequences, and Assets action reference](actions/search-experiences-sequences-and-assets.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/storyscale/latest/actions/search-experiences-sequences-and-assets).

## Add Assets To Sequences



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/storyscale/actions/add-assets-to-sequences/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/storyscale/actions/add-assets-to-sequences/run', {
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
      "data": {},
      "status": {}
    }
  ],
  "meta": {}
}
```

See the full [Add Assets To Sequences action reference](actions/add-assets-to-sequences.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/storyscale/latest/actions/add-assets-to-sequences).
