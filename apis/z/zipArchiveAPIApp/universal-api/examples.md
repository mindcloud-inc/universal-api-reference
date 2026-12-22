# Zip Archive API app Universal API Examples

These examples use the MindCloud API key and Zip Archive API app connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Extract ZIP Archive

Extracts a ZIP archive in Zip Archive API app.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zipArchiveAPIApp/actions/extract-zip-archive/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "file": "https://github.com/githubtraining/hellogitworld/archive/refs/heads/master.zip"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zipArchiveAPIApp/actions/extract-zip-archive/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "file": "https://github.com/githubtraining/hellogitworld/archive/refs/heads/master.zip"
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
      "response": {
        "data": [
          [
            1
          ]
        ],
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

See the full [Extract ZIP Archive action reference](actions/extract-zip-archive.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/zipArchiveAPIApp/latest/actions/extract-zip-archive).

## Create ZIP Archive

Creates a ZIP archive in Zip Archive API app.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zipArchiveAPIApp/actions/create-zip-archive/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zipArchiveAPIApp/actions/create-zip-archive/run', {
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
      "response": {
        "data": [
          [
            1
          ]
        ],
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

See the full [Create ZIP Archive action reference](actions/create-zip-archive.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/zipArchiveAPIApp/latest/actions/create-zip-archive).
