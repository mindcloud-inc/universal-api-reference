# e-Gov Universal API Examples

These examples use the MindCloud API key and e-Gov connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Autocomplete Datasets

Finds datasets in e-Gov by partial name.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eGov/actions/autocomplete-datasets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "交通"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eGov/actions/autocomplete-datasets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "交通"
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
      "match_displayed": "string",
      "match_field": "string",
      "name": "Ava Chen",
      "title": "string"
    }
  ],
  "meta": {}
}
```

See the full [Autocomplete Datasets action reference](actions/autocomplete-datasets.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/eGov/latest/actions/autocomplete-datasets).
