# Amiibo API Universal API Examples

These examples use the MindCloud API key and Amiibo API connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Amiibo by ID



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/amiiboAPI/actions/get-amiibo-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/amiiboAPI/actions/get-amiibo-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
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
      "amiibo": {
        "amiiboSeries": "string",
        "character": "string",
        "gameSeries": "string",
        "head": "string",
        "image": "string",
        "name": "Ava Chen",
        "release": {
          "au": "2026-05-07T12:00:00.000Z",
          "eu": "2026-05-07T12:00:00.000Z",
          "jp": "2026-05-07T12:00:00.000Z",
          "na": "2026-05-07T12:00:00.000Z"
        },
        "tail": "string",
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

See the full [Get Amiibo by ID action reference](actions/get-amiibo-by-id.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/amiiboAPI/latest/actions/get-amiibo-by-id).
