# Cloudmersive Video and Media Universal API Examples

These examples use the MindCloud API key and Cloudmersive Video and Media connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Media Information

Retrieves media information from Cloudmersive Video and Media.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudmersiveVideoAndMedia/actions/get-media-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudmersiveVideoAndMedia/actions/get-media-information/run', {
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
      "BitRate": 1,
      "Duration": 1,
      "FileFormat": "string",
      "FileFormatFull": "string",
      "Height": 1,
      "Size": 1,
      "StartTime": 1,
      "Successful": true,
      "ValidFileFormats": [
        "string"
      ],
      "Width": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Media Information action reference](actions/get-media-information.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/cloudmersiveVideoAndMedia/latest/actions/get-media-information).
